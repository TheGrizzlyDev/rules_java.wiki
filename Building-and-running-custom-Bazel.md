# Building and running custom Bazel

**Project pages:** [Overview and status](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-‐-idea,-implementation-and-backlog) · [Build the custom Bazel](https://github.com/TheGrizzlyDev/rules_java/wiki/Building-and-running-custom-Bazel) · [Demo and integration setup](https://github.com/TheGrizzlyDev/rules_java/wiki/Demo-and-Java-integration-setup) · [Implementation](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-implementation) · [Full backlog](https://github.com/TheGrizzlyDev/rules_java/wiki/Persistent-test-workers-backlog)

## Build and select the custom Bazel binary

Use a conventional Linux build environment with Git, Bazelisk, a C/C++ toolchain, Bash, Python 3, coreutils, and the usual archive tools. Dependency downloads require network access. The fork's `.bazelversion` selects **stock Bazel 9.2.0 as the bootstrap compiler**; that does not make stock Bazel the correct executable for integration tests. The repository's build configuration selects the Java toolchains needed to compile Bazel.

From a directory where you want the three checkouts:

```bash
mkdir -p ptr-work
cd ptr-work

git clone --single-branch \
  --branch persistent-test-runners-testing-module \
  https://github.com/TheGrizzlyDev/bazel.git bazel-ptr
git -C bazel-ptr checkout 9a011a50328fd5909ccdbeacd2542679994aec2d

git clone --single-branch \
  --branch pre-warmed-test-jvm-take-2-persistent-test-info \
  https://github.com/TheGrizzlyDev/rules_java.git rules_java

git clone https://github.com/katre/ptr_demo.git ptr_demo

cd bazel-ptr
USE_BAZEL_VERSION=9.2.0 bazelisk \
  build //src:bazel-dev --jobs=4

cp bazel-bin/src/bazel-dev ../bazel-ptr-custom
cd ..
PTR_BAZEL="$PWD/bazel-ptr-custom"
"$PTR_BAZEL" help test
```

`//src:bazel-dev` is the fork's recommended development target; `//src:bazel` is the standard alternative. Copy the produced executable to a stable location before switching between workspaces. Invoke that absolute path directly for the demo and rules_java. Do not accidentally run plain `bazel`/`bazelisk` and switch back to the stock release. Use the existing Bazel startup configuration and cache locations. Never override `--output_user_root` for these builds or tests.

For evidence of the selected build, retain the source commit and build command, inspect `help test` for `--enable_persistent_test_runners`, and verify worker creation in the actual run logs. A version string alone does not demonstrate that the feature is present or selected.

### NixOS environment used for our actual build

The generic build command above is a conventional-Linux recipe. Our successful build was on NixOS and required a temporary FHS adapter. Initially, shell actions failed to find `cat`, and ProGuard's Python launcher failed to find `env`. Supplying `--action_env=PATH` alone did not fix actions that create their own environment.

For this session, `/tmp/rules-java-build-fhs.sh` is a copy of the installed `steam-run` launcher with two adaptations: bind the host `/tmp` rather than replacing it with an isolated tmpfs, and mount a temporary `/usr/bin` containing links to the FHS tools. Its Bash and `env` shims establish `/bin:/usr/bin` in `PATH`; the `env` shim preserves the multicall coreutils invocation name. This made tools available even for the affected actions. These are temporary host-environment files, **not patches to either fork**, and their Nix store paths are machine-specific.

The commands below use the same build environment and target as the successful session, with its erroneous cache-location override removed. The original run changed `--output_user_root`, bypassed existing action caches, and duplicated build work/storage. That was an agent mistake and must not be repeated:

```bash
cd /tmp/rules-java-katre-bazel
bash /tmp/rules-java-build-fhs.sh env USE_BAZEL_VERSION=9.2.0 \
  bazelisk --batch \
  build //src:bazel-dev \
  --shell_executable=/bin/bash \
  --action_env=PATH --host_action_env=PATH --jobs=4

PTR_BAZEL=/tmp/rules-java-katre-bazel/bazel-bin/src/bazel-dev
```

Use a working FHS development environment on another NixOS machine, or recreate these adaptations for its installed tools. The `/tmp` adapter is not a checked-in setup script and is not portable as-is. `--batch` avoided retaining a Bazel server outside the temporary FHS launch lifecycle. A clean first build is substantial: the successful full build invocation reported roughly 38 minutes, with earlier dependency/toolchain work cached. The separate cache created for rules_java caused additional rebuilding; use the existing cache configuration instead. A checked-in reproducible integration rig remains a TODO.
