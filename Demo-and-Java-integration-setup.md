# Demo and Java integration setup

**Project pages:** [Overview and status](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-‐-idea,-implementation-and-backlog) · [Build the custom Bazel](https://github.com/TheGrizzlyDev/rules_java/wiki/Building-and-running-custom-Bazel) · [Demo and integration setup](https://github.com/TheGrizzlyDev/rules_java/wiki/Demo-and-Java-integration-setup) · [Implementation](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-implementation) · [Full backlog](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-backlog)

## John's demo: reference for the Bazel worker contract

John's [design](https://github.com/katre/ptr_demo/blob/main/ptr_design.md), [test rule](https://github.com/katre/ptr_demo/blob/main/rule/case_check_test_worker.bzl), and [Go worker](https://github.com/katre/ptr_demo/blob/main/pkg/worker/worker.go) show the contract without the extra Java coordinator/child layer:

- `case_check_test` selects `case_checker` as its worker executable.
- The provider declares singleplex execution, a proto or JSON protocol, `CaseCheckWorker` as the mnemonic, stable startup arguments such as `--protocol=proto`, and the two input-file paths as per-test arguments and inputs.
- Bazel starts the executable with `--persistent_worker`. It receives multiple `WorkRequest`s on stdin, compares the requested files, and writes responses containing the same request ID, output, and exit status. Protocol stdout must remain separate from diagnostic output.
- The Go worker has repeated request loops for proto and JSON; it also illustrates the test-specific environment carried in a request. This is a reference for Bazel worker persistence, not proof of Java child-JVM persistence.

From the sibling checkout layout above, run the intended passing demo cases:

```bash
cd ptr_demo
"$PTR_BAZEL" test \
  //test/rule:lower_vs_upper \
  //test/rule:same_files \
  //test/rule:empty_files \
  //test/rule:multiline \
  --enable_persistent_test_runners=CaseCheckWorker \
  --strategy=TestRunner=worker,local \
  --worker_max_instances=CaseCheckWorker=1 \
  --worker_verbose --nocache_test_results \
  --test_timeout=30 --test_output=all
```

These are source-derived demo instructions, **not a passing demo run recorded in this investigation**. Dependencies, including the Go SDK, are declared by the demo's `MODULE.bazel`. The explicit flags avoid relying on implicit `.bazelrc` selection. The enable flag matches the worker mnemonic, whereas `--strategy=TestRunner=...` selects the test-action execution strategy. `worker,local` lets auxiliary actions run locally; inspect the worker log to ensure the intended test action really used a worker. The deliberately failing `different_files` target is excluded. No demo constructor/API migration is tracked here, as requested.

## Run the rules_java integration and reproduce the current failures

For the rules_java checkout itself, `MODULE.bazel` already registers the persistent test runner toolchain. From the sibling layout:

```bash
cd ../rules_java
"$PTR_BAZEL" test \
  //test/java/bazel/rules/test_runner:FifoConnectionTest \
  //test/java/bazel/rules/test_runner:StartupHandshakeTest \
  --enable_persistent_test_runners=JvmTestRunner \
  --strategy=TestRunner=worker,local \
  --worker_max_instances=JvmTestRunner=1 \
  --worker_verbose --keep_going \
  --nocache_test_results --test_timeout=30 --test_output=all
```

Add `//test/java/bazel/rules/test_runner:ShutdownTest` when the checkout includes local commit `177154c` (or its subsequently published revision). At report preparation the published branch tip was `b4b304e`, so a fresh clone does not yet contain this third target.

To use this implementation from a separate Java project, use a local module override and explicitly register the test toolchain in the root module:

```starlark
bazel_dep(name = "rules_java", version = "0.0.0")
local_path_override(
    module_name = "rules_java",
    path = "../rules_java",
)
register_toolchains(
    "@rules_java//java/bazel/rules/test_runner:persistent_test_runner_toolchain",
)
```

Load `java_test` from `@rules_java//java:defs.bzl`, define the test normally, then invoke the custom binary with the same `JvmTestRunner` enable/strategy flags. John's Go demo does not need this override to demonstrate Bazel's generic contract; a separate Java consumer does. The local override selects the rules implementation; it does not select the Bazel binary.

For the disabled-persistence comparison, replace the two execution flags with:

```text
--enable_persistent_test_runners=-JvmTestRunner
--strategy=TestRunner=standalone
```

Both commands currently reproduce failures. Do not advertise this setup as a working warmed-JVM test runner yet.

### Actual fork run and observations

We ran all three targets with the unmodified Bazel fork at `9a011a5` and the rules_java working tree now committed as `177154c`, using the temporary NixOS adapter. The reproduction command below omits the original run's erroneous `--output_user_root` override and retains the existing cache configuration:

```bash
cd /home/antonio/src/rules_java
bash /tmp/rules-java-build-fhs.sh \
  /tmp/rules-java-katre-bazel/bazel-bin/src/bazel-dev \
  --batch \
  test //test/java/bazel/rules/test_runner:FifoConnectionTest \
       //test/java/bazel/rules/test_runner:StartupHandshakeTest \
       //test/java/bazel/rules/test_runner:ShutdownTest \
  --enable_persistent_test_runners=JvmTestRunner \
  --strategy=TestRunner=worker,local \
  --worker_verbose --worker_max_instances=JvmTestRunner=1 \
  --keep_going --lockfile_mode=off \
  --shell_executable=/bin/bash --action_env=PATH --host_action_env=PATH \
  --jobs=2 --test_timeout=30 --nocache_test_results --test_output=all
```

| Execution | Observed outcome |
| --- | --- |
| Persistent workers disabled | All three failed in about 0.4 seconds: `IllegalArgumentException: unrecognized runner arg: @...test.log-0.params`. |
| Persistent workers enabled | Bazel created three non-sandboxed, singleplex `JvmTestRunner` workers. FIFO test failed in 0.4 seconds, handshake in 0.7, shutdown in 0.8. All failed before their regression bodies ran. |
| Missing Java inputs/runfiles | The test jar was logged as `unavailable`; child stderr said `Could not find or load main class com.google.devtools.build.java.testrunner.JvmDriver`. The coordinator reported `Child exited with status 1 before FIFO connection`, including the launch command. |
| Coordinator identity | Workers were destroyed between targets because their tool file sets changed, including target-specific `<name>_extensions.txt` paths even when the manifests were empty. |
| Strategy selection | Worker-only selection initially also blocked an auxiliary test spawn. The completed run used `worker,local` and reported `3 worker` executions plus local auxiliary work; worker creation and worker-loop stack frames confirm the actual test path. |

Representative failure:

```text
Error: Could not find or load main class com.google.devtools.build.java.testrunner.JvmDriver
java.io.IOException: Child startup failed: Child exited with status 1 before FIFO connection
```

The config was readable in this non-sandboxed worker run, so this is not evidence that *every* undeclared input was absent from disk. It demonstrates that the driver/test classpaths were wrong for the selected runfiles context. Missing declarations remain a correctness problem for dependency scheduling, sandboxing, and caching even where a previous build happens to leave a file available.

The single-shot failure has a separate cause: rules_java forces its `test_args` into a paramfile, and Bazel's `TestStrategy` wraps those arguments in another paramfile. The Java adapter expands only one layer, leaving an `@...params` token for the coordinator's strict parser. Worker flagfile expansion takes a different path, so the worker run gets far enough to hit the classpath problem.

Local detailed logs are `/tmp/rules-java-fork-worker-run.log` and the test logs under `/tmp/rules-java-fork-tests/.../testlogs/test/java/bazel/rules/test_runner/`. These paths are session artifacts, not downloadable attachments; the outcomes and essential diagnostics are preserved here.
