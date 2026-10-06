# Persistent test workers backlog

**Project pages:** [Overview and status](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-‐-idea,-implementation-and-backlog) · [Build the custom Bazel](https://github.com/TheGrizzlyDev/rules_java/wiki/Building-and-running-custom-Bazel) · [Demo and integration setup](https://github.com/TheGrizzlyDev/rules_java/wiki/Demo-and-Java-integration-setup) · [Implementation](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-implementation) · [Full backlog](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-backlog)

## Complete local TODO.md snapshot

The following is the complete local checklist at publication preparation. It is copied here so it is available on GitHub without committing `TODO.md` to the code repository. Local paths are retained for provenance; they are not portable links. The older unchecked umbrella timeout item overlaps the three checked substeps; remaining diagnostics and channel/pending-future failure handling are still open. The shutdown implementation was committed as `177154c` after these validation notes were written, and remains unpushed at preparation.

---

# Persistent test runner TODOs

Local working checklist; do not commit this file.

Integration baseline: rules_java `pre-warmed-test-jvm-take-2-persistent-test-info`
at `7bd7bc7`, paired with TheGrizzlyDev/bazel
`persistent-test-runners-testing-module` at `9a011a5`. That Bazel branch already
provides `testing.PersistentTestInfo`, registers provider artifacts as action
inputs, preserves spawn inputs, and normalizes empty test inputs. Those fixes
are prerequisites already implemented, not outstanding TODOs.

Fork validation (2026-10-06): built unmodified TheGrizzlyDev/bazel `9a011a5`
as `/tmp/rules-java-katre-bazel/bazel-bin/src/bazel-dev`. Ran FifoConnectionTest,
StartupHandshakeTest, and ShutdownTest with a 30-second test timeout:

- Persistent runners disabled (`--enable_persistent_test_runners=-JvmTestRunner`,
  `--strategy=TestRunner=standalone`): all three failed in 0.4 seconds because
  the single-shot coordinator rejects Bazel's `@test.log-0.params` argument.
- Persistent runners enabled (`--enable_persistent_test_runners=JvmTestRunner`,
  `--strategy=TestRunner=worker,local`): confirmed three actual JvmTestRunner
  worker executions. All three failed before their regression bodies ran
  (0.4/0.7/0.8 seconds): JvmDriver and the test jar resolve through the
  coordinator's runfiles and are unavailable. The FIFO guard reported early
  child exit with status 1 instead of hanging. Target-specific extension
  manifests also caused coordinator workers to be destroyed between tests.
  Detailed log: `/tmp/rules-java-fork-worker-run.log`.

The successful regression runs below used stock Bazel 9.2.0. They verify
isolated runner behavior, but full fork integration remains failing until
the per-test input/runfiles wiring and single-shot paramfile handling are fixed.

## First priority: fail fast when the test rig is misconfigured

- [x] Bound child FIFO connection with a 30-second default and detect early child
  exit. Clean up aborted FIFO opens and failed-startup resources, report the
  child status and launch command, and preserve deliberate debugger suspension.
  Standalone real-process regression demo covers missing driver, no connection,
  partial connection, debugger-mode child exit, interruption, and successful IPC.
  Bazel regression target //test/java/bazel/rules/test_runner:FifoConnectionTest
  passed all six scenarios in 3.4 seconds with --test_timeout=30. A direct demo
  of the built coordinator with a missing driver exited with status 1 in 1.93
  seconds, printed the startup failure and command, and left no IPC directories.
  Post-startup and shutdown waits remain separate unfinished work.

- [x] Include SessionReady in the shared 30-second startup budget. Detect child
  exit and invalid startup messages; kill the child before closing a blocked
  reader, and remove startup IPC resources on failure. StartupHandshakeTest
  passed five real-child scenarios under Bazel with --test_timeout=30: silent
  handshake (1.10 s), child exit (0.30 s), wrong message (0.43 s), delayed FIFO
  connection plus silence (1.03 s), and successful execution beyond the startup
  deadline (1.98 s). The existing six-case FIFO regression also passed.

- [x] Bound post-test child exit and output draining with a shared, configurable
  30-second shutdown grace period (bazel.persistent.shutdown_timeout_seconds).
  A stuck shutdown fails the request even if the test returned 0; kill the child
  and bound failure-cleanup joins. ShutdownTest passed a stuck shutdown hook
  (1.13 s with a 1-second grace), normal success (0.15 s), and normal failure
  (0.16 s), checking final output, IPC cleanup, and reader/drain thread cleanup.
  StartupHandshakeTest and FifoConnectionTest also passed under Bazel.

- [ ] Make incorrect test-rig configuration fail immediately with actionable
  diagnostics, rather than leaving us waiting 900 seconds for a deadlock.
  Validate the selected Bazel build, provider availability, toolchain resolution,
  persistent-test flag and execution strategy, config, Java executable,
  classpath, extension files, and IPC prerequisites before starting a test.
  In the integration rig, treat an unexpectedly missing provider or a fallback
  to non-worker execution as a configuration error, while preserving deliberate
  compatibility with ordinary Bazel outside the rig.
- [ ] Bound FIFO opening, startup handshakes, and shutdown waits with short,
  configurable deadlines. Monitor child exit while waiting; a child that fails
  before opening its pipes must not leave the coordinator blocked forever.
  Report the failed phase, command, child exit status, and captured stderr.
- [ ] Propagate broken channels and reader failures to pending session/store
  futures. Clean up child processes, drain threads, pipes, and temporary files
  on failure. Add negative integration cases proving that bad configuration and
  early child death fail promptly without relying on Bazel's full test timeout.

## Correct execution through Bazel's persistent worker infrastructure

- [ ] Declare the complete per-test input closure: generated config, test and
  dependency jars, driver jars, Java runtime files, extension files, and test
  data. Bazel substitutes the coordinator's FilesToRunProvider before creating
  the test action, so preserving action inputs alone does not preserve the
  original java_test runfiles. The current provider's test_inputs contains only
  extension files.
- [ ] Define per-test path and runfiles handling. Config entries currently use
  runfiles paths but the coordinator resolves them through its own runfiles.
  Supply the test's runfiles context or use declared exec paths consistently;
  support external repositories and manifest-only runfiles as appropriate.
- [ ] Pass WorkRequest.environment through the worker handler to each child.
  Merge it with the coordinator's base environment without leaking values
  between requests. Preserve test filters, sharding, test names, temporary
  directories, coverage settings, and XML/output paths.
- [ ] Reproduce required per-test setup: working directory, path normalization,
  temporary/output directory creation, and output collection. Audit behavior
  normally supplied by test-setup.sh, which Bazel's worker path bypasses.
- [ ] Move ordinary test arguments into per-request arguments and separate them
  from coordinator options with a defined delimiter. Verify java_test args,
  --test_arg, wrapper flags, and test filters; ensure they neither become sticky
  worker startup arguments nor cause the coordinator parser to reject them.
- [ ] Fix and verify single-shot fallback. Avoid unnecessary nested paramfiles
  or expand them correctly, handle quoting/escaping consistently, and check
  execution with persistent runners disabled as well as with ordinary Bazel.

## Stable coordinator sharing and extension identity

- [ ] Keep worker tools stable across tests that should share a coordinator.
  Target-specific <name>_extensions.txt paths currently change the worker tool
  hash even for identical extension contents, invalidating existing workers.
- [ ] Track extension code and its dependencies without treating every scanned
  ordinary test dependency as a coordinator tool. Connect the existing scan
  digests/manifests to the chosen identity scheme, or remove unused machinery
  once an alternative is implemented.
- [ ] Define where extension state lives and which changes restart a coordinator
  versus invalidate a child JVM. Extensions currently load in JvmDriver, despite
  the provider helper's documentation describing coordinator-side loading.

## Actual child JVM persistence and safe reuse

- [ ] Implement dispatch into a reusable JVM. The current reuse path logs a
  match, releases it, and then starts a new child anyway.
- [ ] Extend the child protocol and JvmDriver with a repeated-test dispatch loop
  carrying per-test configuration and arguments. Retain channels and process
  tracking across requests instead of closing them after each test.
- [ ] Stop sending WorkerShutdown after every TestFinished. Align worker, JVM,
  and test lifecycle callbacks with their actual lifetimes, and shut down pooled
  children and shared resources when the coordinator exits.
- [ ] Use a test execution entry point that can return a result without killing
  the child JVM. The default BazelTestRunner calls System.exit; define how other
  test code calling System.exit is handled.
- [ ] Define test isolation and reset state between invocations, including class
  loading, static state, system properties, threads, output routing, and per-test
  resources. Decide how updated jars and per-request environment/cwd changes
  can be honored safely in an already-running JVM.
- [ ] Strengthen JVM compatibility checks. Disjoint classpaths currently pass;
  include runtime identity, JVM flags, driver and extension identity, classpath
  ordering, and an explicit policy for missing/added/changed jars. Treat failed
  digest reads as errors rather than accepting the shared "unavailable" value.
- [ ] Make pool capacity, eviction, failure recovery, and cleanup match the
  intended lifecycle. Decide whether the current fixed capacity of four and
  overflow when all JVMs are busy are appropriate.

## End-to-end validation and remaining platform behavior

- [ ] Establish a repeatable rig using the intended custom Bazel build and local
  rules_java override. First milestone: two distinct Java tests complete through
  the same coordinator with correct inputs, arguments, environments, and output.
  Assert coordinator reuse explicitly instead of inferring it from passing tests.
- [ ] Prove child JVM reuse separately by observing child identity across test
  invocations, then verify isolation and invalidation after code/config changes.
- [ ] Cover pass/fail results, data files, external runfiles, dependency and
  extension edits, sharding, repeated runs, XML output, coverage, worker restart,
  child crashes, timeouts, and single-shot fallback. Existing worker and wire
  tests do not establish these integration guarantees.
- [ ] Define cancellation and timeout behavior for the current singleplex runner;
  propagate termination to children and clean up resources. Multiplexing is
  currently unsupported and should remain disabled until implemented and tested.
- [ ] Verify --run_under and coverage wrappers against Bazel's worker argument
  stripping; the current implementation only strips test-setup.sh and may leave
  other wrappers in the worker startup command.
- [ ] Add Windows IPC support or explicitly constrain the persistent toolchain
  to supported platforms with a working fallback. Current IPC requires mkfifo,
  and the Windows launcher path does not emit persistent-test state.
