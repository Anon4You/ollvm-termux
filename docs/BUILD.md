# Building ollvm-termux

`ollvm-termux` ships from one source tree, with **no edits to any LLVM file**:

| Target | How | Platforms |
|---|---|---|
| **Termux release** (obfuscator built into clang) | llvm-custom bionic build via `workflow_dispatch` | Termux aarch64 / x86_64 |
| **clang/opt toolchain** (obfuscator built in) | LLVM static extension (`LLVM_EXTERNAL_PROJECTS` + `LINK_INTO_TOOLS`) | Linux, Windows, macOS |
| **loadable plugin** `Obfuscator.so` | standalone build against an installed LLVM (`-fpass-plugin`) | Linux, macOS |

> **Windows note:** loadable pass plugins need the host LLVM built with
> `-DLLVM_EXPORT_SYMBOLS_FOR_PLUGINS=ON`, which the prebuilt toolchains don't ship. On Windows use
> the **static extension** (§2) — the pass is compiled straight into `clang`/`opt`.

If you just want Termux binaries, skip building: grab a [release](../../releases).
The release workflow is described in [§6](#6-ci). The rest of this page covers
building the same passes into your own LLVM 21 tree or as a loadable plugin.

---

## 1. Prerequisites

Common to every build:

- **CMake ≥ 3.20**
- **Ninja** (recommended generator)
- **Python 3** (generates the AES stub bitcode header)
- A **C++17** compiler
- **git**

Mode-specific:

| Build | Also needs |
|---|---|
| Static extension (toolchain) | A checkout of **stock LLVM** (`release/21.x`) and an **external `clang`** on `PATH` (see the cycle note below) |
| Loadable plugin | An **installed LLVM 21** with CMake config + dev headers (`llvm-21-dev`) and `clang-21` |

> [!NOTE]
> The releases are built against **LLVM 21** (NDK r30). The pass sources still
> contain compatibility guards for newer LLVM versions, but 21 is the supported
> and released target.

### The external-clang requirement (static extension only)

The AES runtime stub is compiled to LLVM bitcode by `clang`. When the obfuscator is linked *into*
the tools (`LINK_INTO_TOOLS`), it **cannot** use the in-tree `clang` being built — that would form a
dependency cycle (`clang` → `LLVMExtensions` → `Obfuscator` → aes → `clang`). So the build uses a
**separate, already-installed `clang`** found on `PATH`. Any reasonably recent clang works; its
bitcode is read by the LLVM 21 you're building (LLVM reads older bitcode).

- **Linux:** `sudo apt-get install -y clang` (or `clang-NN`)
- **Windows:** `choco install llvm` (provides `C:\Program Files\LLVM\bin\clang.exe`)
- **macOS:** the Xcode/Homebrew `clang` on `PATH`

---

## 2. Static extension — full toolchain (Linux / macOS)

Builds `clang`, `opt`, etc. with the obfuscator compiled in.

```bash
# stock LLVM + ollvm-termux side by side
git clone --depth 1 --branch release/21.x https://github.com/llvm/llvm-project
git clone https://github.com/Anon4You/ollvm-termux

sudo apt-get install -y ninja-build cmake python3 clang    # external clang for the aes stub

cmake -S llvm-project/llvm -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DLLVM_ENABLE_PROJECTS="llvm;clang" \
  -DLLVM_ENABLE_RTTI=ON -DLLVM_ENABLE_EH=ON \
  -DLLVM_TARGETS_TO_BUILD="X86;AArch64;ARM;RISCV" \
  -DLLVM_INCLUDE_TESTS=OFF -DLLVM_BUILD_TESTS=OFF \
  -DLLVM_INCLUDE_BENCHMARKS=OFF -DLLVM_BUILD_BENCHMARKS=OFF \
  -DLLVM_INCLUDE_EXAMPLES=OFF \
  -DCLANG_INCLUDE_TESTS=OFF -DCLANG_ENABLE_STATIC_ANALYZER=OFF -DCLANG_ENABLE_ARCMT=OFF \
  -DLLVM_ENABLE_ASSERTIONS=OFF \
  -DLLVM_DISTRIBUTION_COMPONENTS="clang;clang-resource-headers;opt" \
  -DLLVM_EXTERNAL_PROJECTS=Obfuscator \
  -DLLVM_EXTERNAL_OBFUSCATOR_SOURCE_DIR="$PWD/ollvm-termux" \
  -DLLVM_OBFUSCATOR_LINK_INTO_TOOLS=ON \
  -DCMAKE_INSTALL_PREFIX="$PWD/install"

# install-distribution builds ONLY the shipped components (clang, opt + their
# libs), not the ~40 other standalone llvm-* tools — a big time saving.
cmake --build build --target install-distribution
```

> Want the full toolchain (`llvm-*` tools, `lld`, …)? Drop `LLVM_DISTRIBUTION_COMPONENTS`
> and build `--target install` instead — slower and much larger.

The three obfuscator flags are the whole integration:

- `LLVM_EXTERNAL_PROJECTS=Obfuscator` — register ollvm-termux as an external LLVM project
- `LLVM_EXTERNAL_OBFUSCATOR_SOURCE_DIR=<ollvm-termux dir>` — where its `CMakeLists.txt` lives
- `LLVM_OBFUSCATOR_LINK_INTO_TOOLS=ON` — statically link it into clang/opt

Trim `LLVM_TARGETS_TO_BUILD` to what you need (e.g. just `X86`) for a much faster build.

### Static extension on Windows (MSVC)

From an **x64 Native Tools** developer prompt (or after `choco install llvm ninja`):

```bat
git clone --depth 1 --branch release/21.x https://github.com/llvm/llvm-project
git clone https://github.com/Anon4You/ollvm-termux

cmake -S llvm-project\llvm -B build -G Ninja ^
  -DCMAKE_BUILD_TYPE=Release ^
  -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL ^
  -DLLVM_ENABLE_PROJECTS="llvm;clang" ^
  -DLLVM_ENABLE_RTTI=ON -DLLVM_ENABLE_EH=ON ^
  -DLLVM_TARGETS_TO_BUILD="X86;AArch64;ARM;RISCV" ^
  -DLLVM_INCLUDE_TESTS=OFF -DLLVM_BUILD_TESTS=OFF ^
  -DLLVM_INCLUDE_BENCHMARKS=OFF -DLLVM_BUILD_BENCHMARKS=OFF ^
  -DLLVM_INCLUDE_EXAMPLES=OFF ^
  -DCLANG_INCLUDE_TESTS=OFF -DCLANG_ENABLE_STATIC_ANALYZER=OFF -DCLANG_ENABLE_ARCMT=OFF ^
  -DLLVM_ENABLE_ASSERTIONS=OFF ^
  -DLLVM_PARALLEL_LINK_JOBS=1 ^
  -DLLVM_DISTRIBUTION_COMPONENTS="clang;clang-resource-headers;opt" ^
  -DLLVM_EXTERNAL_PROJECTS=Obfuscator ^
  -DLLVM_EXTERNAL_OBFUSCATOR_SOURCE_DIR=%CD%\ollvm-termux ^
  -DLLVM_OBFUSCATOR_LINK_INTO_TOOLS=ON ^
  -DCMAKE_INSTALL_PREFIX=%CD%\install

cmake --build build --target install-distribution
```

`LLVM_PARALLEL_LINK_JOBS=1` keeps peak RAM sane during the big links.

---

## 3. Loadable plugin — `Obfuscator.so` (Linux / macOS)

Builds only the pass, against an **installed** LLVM 21. No LLVM source build needed — fast.

```bash
wget -qO llvm.sh https://apt.llvm.org/llvm.sh && chmod +x llvm.sh && sudo ./llvm.sh 21
sudo apt-get install -y ninja-build clang-21 llvm-21 llvm-21-dev

git clone https://github.com/Anon4You/ollvm-termux
cmake -S ollvm-termux -B build -G Ninja \
  -DLLVM_DIR=/usr/lib/llvm-21/lib/cmake/llvm \
  -DCMAKE_C_COMPILER=clang-21 -DCMAKE_CXX_COMPILER=clang++-21 \
  -DCMAKE_BUILD_TYPE=Release
ninja -C build Obfuscator            # -> build/Obfuscator.so
```

> On distros that already ship LLVM 21, the `llvm.sh` step is unnecessary —
> just `apt-get install llvm-21-dev clang-21`.

---

## 4. Verify the build

```bash
cat > ann.c <<'EOF'
#define OBF(spec) __attribute__((annotate("obf: " spec)))
OBF("mba, bcf, split")
int secret(int x){ int a=x*3+7; for(int i=0;i<x;i++) a+=(i^a); return a; }
EOF

# emit IR (any clang)
clang -O0 -emit-llvm -S ann.c -o ann.ll
```

**Static-extension toolchain** — the pass is built in, no plugin flag:

```bash
./install/bin/opt -passes=obfuscation ann.ll -S -o ann.obf.ll
./install/bin/opt -passes=verify ann.obf.ll -disable-output && echo OK
```

**Loadable plugin** — load the `.so`:

```bash
opt-21 -load-pass-plugin=./build/Obfuscator.so -passes=obfuscation ann.ll -S -o ann.obf.ll
```

`@secret` should grow substantially; an unannotated function is left untouched.

---

## 5. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Unable to locate package clang-21 / llvm-21-dev` | Add apt.llvm.org: `sudo ./llvm.sh 21` (see §3). |
| `fatal error: aes_stub_bc.inc: No such file` | The AES stub header wasn't generated before compile. Make sure you built with the current `CMakeLists.txt` (the dependency ordering is handled by `add_dependencies(obj.Obfuscator aes_stub_inc)`). Reconfigure from clean. |
| `aes stub: external clang not found` | No `clang` on `PATH` for the stub. Install one (§1) — the in-tree clang can't be used under `LINK_INTO_TOOLS`. |
| dependency-cycle error at configure | The aes stub picked the in-tree clang. Ensure an **external** clang is found first, or that `LLVM_OBFUSCATOR_LINK_INTO_TOOLS=ON` is set so ollvm-termux switches to the external clang automatically. |
| `-load-pass-plugin` aborts on Windows | Loadable plugins aren't supported on Windows. Use the static extension (§2). |
| `Option '…' registered more than once` | A second copy of LLVM's global state. Don't pass `LINK_COMPONENTS` to the plugin / don't static-link LLVM into the `.so`. |

---

## 6. CI

`.github/workflows/release.yml` is a manual (`workflow_dispatch`) bionic build modeled on
llvm-custom's workflows. Inputs: `version` (NDK/LLVM release, e.g. `30`), optional `revision`,
and PGO/MLGO/LTO toggles. It builds aarch64 and x86_64 in parallel in the pinned llvm-custom
Docker image, injects this repo with:

```
-DLLVM_EXTERNAL_PROJECTS=Obfuscator
-DLLVM_EXTERNAL_OBFUSCATOR_SOURCE_DIR=/work
-DLLVM_OBFUSCATOR_LINK_INTO_TOOLS=ON
-DAES_STUB_TARGET=<target><api>
```

and publishes `ollvm-termux-r<version><revision>-<target>.tar.xz` to release
`llvm-r<version>` with `allowUpdates` + `replacesArtifacts`, like llvm-custom does.
Do not build LLVM on-device; Termux does not have enough memory.
