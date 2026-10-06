# Persistent test workers implementation

**Project pages:** [Overview and status](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-‐-idea,-implementation-and-backlog) · [Build the custom Bazel](https://github.com/TheGrizzlyDev/rules_java/wiki/Building-and-running-custom-Bazel) · [Demo and integration setup](https://github.com/TheGrizzlyDev/rules_java/wiki/Demo-and-Java-integration-setup) · [Implementation](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-implementation) · [Full backlog](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-backlog)

## How the Bazel implementation works

The current API is implemented by [PersistentTestInfo](https://github.com/TheGrizzlyDev/bazel/blob/9a011a50328fd5909ccdbeacd2542679994aec2d/src/main/java/com/google/devtools/build/lib/analysis/test/PersistentTestInfo.java). Rules return `testing.PersistentTestInfo(...)` alongside their normal providers.

| Provider field | Responsibility |
| --- | --- |
| `ctx` | Gives the native provider constructor the rule context needed to resolve executable/runfiles information. |
| `worker_executable` | A `File` or `FilesToRunProvider` for the process Bazel starts. For this rules_java branch, it is the coordinator. |
| `worker_args` | Stable startup arguments; changing these affects worker identity. |
| `worker_tools` | Code/tools affecting worker identity and invalidation. These should be stable across tests intended to share a worker. |
| `test_args` | Per-test arguments, supplied through flagfiles / `WorkRequest.arguments`. |
| `test_inputs` | Per-test artifacts which must be declared as test-action inputs. Listing a path in an argument is not a substitute for declaring its artifact. |
| `worker_key_mnemonic` | Used by worker selection, limits, and the persistent-test enable filter. Here it is `JvmTestRunner`; in John's demo it is `CaseCheckWorker`. |
| `multiplex`, `requires_worker_protocol` | Specify concurrency/protocol support. rules_java currently declares singleplex and proto. |

The implementation proceeds through analysis and execution:

1. [RuleConfiguredTargetBuilder](https://github.com/TheGrizzlyDev/bazel/blob/9a011a50328fd5909ccdbeacd2542679994aec2d/src/main/java/com/google/devtools/build/lib/analysis/RuleConfiguredTargetBuilder.java) reads the provider and substitutes its worker executable's `FilesToRunProvider` before creating the test action. This happens on provider presence; the later enable filter does not undo that substitution for single-shot execution.
2. [TestActionBuilder](https://github.com/TheGrizzlyDev/bazel/blob/9a011a50328fd5909ccdbeacd2542679994aec2d/src/main/java/com/google/devtools/build/lib/analysis/test/TestActionBuilder.java) includes worker-executable files, worker tools, and test inputs in the action input closure. Antonio's fork adds this registration. It cannot recover original Java test runfiles that rules_java never supplied to the provider after executable substitution.
3. [TestStrategy](https://github.com/TheGrizzlyDev/bazel/blob/9a011a50328fd5909ccdbeacd2542679994aec2d/src/main/java/com/google/devtools/build/lib/analysis/test/TestStrategy.java) expands startup/per-test command lines and materializes per-test paramfiles. [StandaloneTestStrategy](https://github.com/TheGrizzlyDev/bazel/blob/9a011a50328fd5909ccdbeacd2542679994aec2d/src/main/java/com/google/devtools/build/lib/exec/StandaloneTestStrategy.java) marks enabled test spawns as worker-capable and selects worker tools. Antonio's fork preserves `action.getInputs()` instead of replacing the spawn inputs with the provider's incomplete list.
4. [WorkerParser](https://github.com/TheGrizzlyDev/bazel/blob/9a011a50328fd5909ccdbeacd2542679994aec2d/src/main/java/com/google/devtools/build/lib/worker/WorkerParser.java) removes the ordinary `test-setup.sh` wrapper for worker startup, resolves the executable's exec path, separates flagfiles from startup arguments, and adds `--persistent_worker`. Coverage / `--run_under` wrapper handling still requires verification.
5. [WorkerSpawnRunner](https://github.com/TheGrizzlyDev/bazel/blob/9a011a50328fd5909ccdbeacd2542679994aec2d/src/main/java/com/google/devtools/build/lib/worker/WorkerSpawnRunner.java) acquires a compatible worker, supplies expanded request arguments and input metadata, and receives its response. Stable startup arguments, environment, and tool identity determine whether a worker can be shared; tool changes cause invalidation.
6. Test-specific variables (`TEST_*`, `TESTBRIDGE_*`, `COVERAGE_*`, plus selected individual variables such as `XML_OUTPUT_FILE`) are separated from the worker's stable environment and sent in [WorkRequest.environment](https://github.com/TheGrizzlyDev/bazel/blob/9a011a50328fd5909ccdbeacd2542679994aec2d/src/main/protobuf/worker_protocol.proto). That allows tests with different output paths/sharding/filter settings to share a worker. The worker implementation must apply the request environment itself; rules_java currently drops it.

The two additional Bazel commits are [009d2e9](https://github.com/TheGrizzlyDev/bazel/commit/009d2e9) (provider namespace) and [9a011a5](https://github.com/TheGrizzlyDev/bazel/commit/9a011a50328fd5909ccdbeacd2542679994aec2d) (action input registration, preserved spawn inputs, empty-input normalization). These are implemented prerequisites, not open items in the checklist.

## How the rules_java implementation works

There are two protocols and two distinct persistence goals:

```mermaid
flowchart LR
    B["Bazel worker machinery"] -->|"WorkRequest: args, inputs, environment"| C["PersistentTestRunner coordinator"]
    C -->|"WorkResponse: result and captured output"| B
    C <-->|"Framed messages over two POSIX FIFOs"| D["JvmDriver in child JVM"]
    D --> T["Test main and extension hooks"]
    D <-->|"StoreGet / StoreSet"| S["CoordinatorStore, owned by coordinator"]
```

The store messages physically travel over the same coordinator/driver FIFO channel; the diagram shows their logical endpoint.

### Analysis: toolchain, wrapper, configuration, and provider

- [The toolchain BUILD](https://github.com/TheGrizzlyDev/rules_java/blob/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/test_runner/BUILD.bazel) selects the `persistent_test_runner` binary and `jvm_driver` additional Java dependencies through [jvm_test_info.bzl](https://github.com/TheGrizzlyDev/rules_java/blob/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/jvm_test_info.bzl). The toolchain type is `//java/bazel/rules:jvm_test_toolchain_type`.
- [bazel_java_binary.bzl](https://github.com/TheGrizzlyDev/rules_java/blob/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/bazel_java_binary.bzl) resolves that toolchain for `java_test`, creates a wrapper, and writes a target-specific `<name>_test_runner_config.pb`. Despite the suffix, this config is currently **UTF-8 `key=value` text**, parsed by `Config.java`, not a protobuf message. It describes the Java executable, main/driver class, JVM flags, labeled classpath entries, driver classpath, coverage main, and extension manifest. Most referenced files use runfiles paths.
- [extensions.bzl](https://github.com/TheGrizzlyDev/rules_java/blob/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/test_runner/extensions.bzl) scans dependency jars for extension metadata. `ScanJvmTestRunnerExtensions` emits class lists and digests; `ExtensionAggregator` creates a target-specific manifest. The current provider treats all scanned jars plus that manifest as worker tools, which makes ordinary test dependency differences invalidate coordinator sharing.
- [persistent_test_info.bzl](https://github.com/TheGrizzlyDev/rules_java/blob/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/test_runner/persistent_test_info.bzl) emits `testing.PersistentTestInfo` only if that attribute exists, preserving ordinary-Bazel loading. It sets the coordinator executable, singleplex proto mode, `JvmTestRunner`, and `--config=<execpath>` as per-test arguments. Currently `test_inputs` contains only the extension tool set; the full config/test/driver/runtime/data closure is missing.
- The normal wrapper resolves config/runner through the test's runfiles and forwards arguments. The native-provider route substitutes the coordinator and therefore does not automatically preserve that per-test wrapper/runfiles context.

### Execution: coordinator and child driver

[PersistentWorker.java](https://github.com/TheGrizzlyDev/rules_java/blob/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/test_runner/persistent_worker/PersistentWorker.java) implements the outer singleplex protobuf worker loop. With `--persistent_worker`, it reads delimited requests, combines sticky startup arguments with request arguments, captures stdout/stderr to keep protocol stdout clean, and returns the matching request ID, exit code, and output. Without the flag, it dispatches once and exits. It currently expands paramfiles only one layer, and its handler interface forwards arguments/output streams but not the request environment. Cancellation and multiplexing are not implemented.

[PersistentTestRunner.java](https://github.com/TheGrizzlyDev/rules_java/blob/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/test_runner/PersistentTestRunner.java) parses `--config`, supports an argument separator for forwarded test arguments, resolves the runtime/classpath, fingerprints jars, consults `JvmPool`, and constructs a child JVM command. It supports wrapper flags, a classpath jar for long command lines, and some coverage/debug handling. It creates two FIFOs and supplies their paths in `BAZEL_PERSISTENT_IPC_C2J` and `BAZEL_PERSISTENT_IPC_J2C`. It drains child output and translates child completion into the outer test result.

The coordinator sends `SessionStart`, waits for `SessionReady` under the startup budget, and sends `WorkerStart`. [JvmDriver.java](https://github.com/TheGrizzlyDev/rules_java/blob/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/test_runner/JvmDriver.java) opens the corresponding FIFOs, completes the handshake, loads extension classes, invokes worker/JVM/test start hooks in priority order, and reflectively invokes the selected test `main`. If `main` returns, it sends `TestFinished`, waits for `WorkerShutdown`, and runs shutdown hooks in reverse order. A shutdown hook also handles JVM termination. Tests calling `System.exit` terminate this JVM; EOF/process status are then used by the coordinator.

The [extension API](https://github.com/TheGrizzlyDev/rules_java/tree/pre-warmed-test-jvm-take-2-persistent-test-info/java/bazel/rules/test_runner/extension) exposes worker, JVM, and test lifecycle hooks and a typed shared store. The actual extension instances currently live **inside the child JVM**, not in the coordinator, despite commentary in the provider helper suggesting coordinator loading. Store requests go over the FIFO wire to the in-memory `CoordinatorStore`; pending store futures still need failure propagation when a channel breaks.

### What is persistent today, and what is not

Bazel can keep the **coordinator** process alive across requests, subject to stable worker identity. The coordinator owns the shared store and a nominal four-slot JVM pool. However, `tryReuse` currently only logs that an idle JVM would be reusable, releases it, and then falls through to spawn a fresh JVM. The driver executes one test, the coordinator sends `WorkerShutdown` after that test, and channels/process resources are closed. There is no repeated-test dispatch into a live child JVM.

Consequently, the feature does **not yet deliver warmed child-JVM reuse or a demonstrated speedup**. That will require a repeated-dispatch protocol, an execution entry point that returns instead of calling `System.exit`, lifecycle changes, a stricter JVM compatibility model, and a defined state-reset/isolation policy. Coordinator reuse and child reuse must be measured separately.
