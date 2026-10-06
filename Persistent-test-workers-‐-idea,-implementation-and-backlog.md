# Persistent test workers — idea, implementation and backlog

**Project pages:** [Overview and status](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-‐-idea,-implementation-and-backlog) · [Build the custom Bazel](https://github.com/TheGrizzlyDev/rules_java/wiki/Building-and-running-custom-Bazel) · [Demo and integration setup](https://github.com/TheGrizzlyDev/rules_java/wiki/Demo-and-Java-integration-setup) · [Implementation](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-implementation) · [Full backlog](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-backlog)

This page tracks the integration of John Cater's persistent-test-runner support in Bazel with this fork of `rules_java`, and the work still needed to reuse warmed Java test JVMs safely.

**Current state:** the custom Bazel binary builds, and Bazel really starts `JvmTestRunner` workers. The Java integration does **not** yet execute the regression test bodies: child startup fails because the driver/test classpath is resolved against the coordinator's runfiles. With persistent execution disabled, single-shot execution also fails on a nested paramfile. The startup guard reports the child failure promptly, so the observed worker failures take less than one second rather than hanging until a long test timeout. Passing isolated regression tests do not establish successful fork integration or JVM reuse.

## Repositories, branches, and how we got here

| Component | Checkout / reference | Role |
| --- | --- | --- |
| John's Bazel work | [katre/bazel, persistent-test-runners](https://github.com/katre/bazel/tree/persistent-test-runners) | Adds a general test-rule opt-in to Bazel's persistent worker infrastructure. |
| John's example | [katre/ptr_demo, main](https://github.com/katre/ptr_demo/tree/main), inspected at `e4a4dd9aba097e2d61547d779e7ec8f97115e2df` | A Go case-insensitive file comparison test worker, showing the rule/provider and worker-protocol contract independently of Java. |
| Antonio's Bazel fork | [TheGrizzlyDev/bazel, persistent-test-runners-testing-module](https://github.com/TheGrizzlyDev/bazel/tree/persistent-test-runners-testing-module), built at `9a011a50328fd5909ccdbeacd2542679994aec2d` | Builds on John's work, moves the provider into `testing`, and fixes provider-artifact registration and spawn input preservation. |
| This rules_java fork | [pre-warmed-test-jvm-take-2](https://github.com/TheGrizzlyDev/rules_java/tree/pre-warmed-test-jvm-take-2) | The newer JVM coordinator/driver design. |
| Active rules_java integration | [pre-warmed-test-jvm-take-2-persistent-test-info](https://github.com/TheGrizzlyDev/rules_java/tree/pre-warmed-test-jvm-take-2-persistent-test-info) | Adapts that design to Bazel's `testing.PersistentTestInfo` API. |

The older remote `pre-warmed-test-jvm` branch was removed. Work continues on the `take-2-persistent-test-info` branch.

The initial source audit paired rules_java `7bd7bc7` with John's Bazel work and his demo. Comparing Antonio's additional Bazel commits showed that several apparent prerequisites were already solved: the `testing.PersistentTestInfo` namespace, registering provider artifacts as test-action inputs, preserving the action's existing spawn inputs, and treating empty `test_inputs` as unset. The remaining gaps are therefore not all Bazel-side prerequisites; much of the next work concerns rules_java's declared inputs, path model, environment forwarding, and JVM lifecycle.

The first implementation work focused on fast feedback. A broken child could block opening named pipes, waiting for `SessionReady`, or waiting for process exit/output drains. We split these into separate changes and demonstrated each with real child processes. The user requested a 30-second test timeout to allow JVM warmup while avoiding the previous 900-second wait.

Initially, the regression targets passed using stock Bazel 9.2.0. That build lacks the provider, so rules_java skips provider emission and those results only demonstrate isolated runner behavior through the wrapper. We then built and tested with the intended fork. That exposed both the runfiles/classpath failure in actual worker execution and the single-shot paramfile failure described below.

## Status of the latest changes

| Change | Commit / publication state | Validation |
| --- | --- | --- |
| Bound FIFO connection and detect early child exit | [46ac6b8](https://github.com/TheGrizzlyDev/rules_java/commit/46ac6b8b694cf7edf5c8095074193beacd0c0539), committed and pushed | Six real-process cases: missing driver, no connection, partial connection, debugger-mode exit, interruption, and successful IPC. The fork integration run also exercised prompt reporting of a missing driver. |
| Include `SessionReady` in one shared startup budget | [b4b304e](https://github.com/TheGrizzlyDev/rules_java/commit/b4b304e040a125a7db942f62626931febe9f0ef0), committed and pushed | Five real-child cases: silence, exit, wrong message, delayed connection plus silence, and execution continuing beyond the startup deadline. Passed in isolation under stock Bazel. |
| Bound child exit and output draining after test completion | `177154c` — **committed locally; not pushed at publication preparation** | A stalled shutdown hook fails after the configured grace even if `TestFinished` reported 0. Normal success/failure retain their result and final output. These cases passed in isolation under stock Bazel; the fork fails before this test body can run. |

The latest commit adds `bazel.persistent.shutdown_timeout_seconds`, default 30, and a shared budget for child exit plus stdout/stderr draining. Failure cleanup uses bounded waits. The regression test uses a one-second grace to demonstrate a ten-second shutdown hook is terminated in about 1.13 seconds; normal success and failure took about 0.15 and 0.16 seconds. The local checklist remains untracked and is not included in any commit.

The startup setting is `bazel.persistent.startup_timeout_seconds`, default 30. Both settings are **coordinator JVM system properties**, not test-main arguments or Bazel flags. Deliberate debugger suspension exempts the startup deadline while still detecting child exit. Bazel's `--test_timeout=30` is a separate outer guard; startup, test execution, and shutdown budgets do not each reserve additional time beyond that outer timeout.

## Next milestones and acceptance evidence

1. Fix the driver/test input and path model in small steps, first demonstrating successful child startup under the custom Bazel fork. Then complete the declared per-test closure, including configuration, runtime, data, and runfiles behavior.
2. Forward request environment and test arguments with correct per-test setup; repair and test single-shot paramfile handling.
3. Stabilize coordinator identity across two distinct tests. Require logs showing the same coordinator worker, correct inputs/output, and independent per-test environments; passing tests alone are insufficient.
4. Implement repeated child-JVM dispatch and isolation. Require the same child identity across compatible test invocations, plus restart/invalidation after incompatible code or configuration changes.

Keep outer regression test timeouts at 30 seconds for feedback. Continue to show the issue, resolve material clarification, provide a short plan, implement one bounded piece, and demonstrate the result before moving on. The complete checklist below remains the tracking source; its checked items describe isolated implementations, not completed end-to-end integration.
