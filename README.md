<div align="center">

# ollvm-termux

**OLLVM-style obfuscator compiled into LLVM 21 · Termux/bionic · aarch64 + x86_64**

![Platform](https://img.shields.io/badge/platform-Termux%20bionic%20aarch64%20%7C%20x86__64-16A34A)
![LLVM](https://img.shields.io/badge/LLVM-21.x-262D3A?logo=llvm&logoColor=white)
![License](https://img.shields.io/badge/license-Apache--2.0%20WITH%20LLVM--exception-4C7EF3)

</div>

---

`ollvm-termux` builds the xollvm obfuscation passes statically into the
**LLVM 21** clang used by the Termux bionic toolchain line. Release artifacts
are full clang toolchains, produced with the
[HomuHomu833/llvm-custom](https://github.com/HomuHomu833/llvm-custom) build
recipes against the NDK r30 (LLVM 21) sources. No LLVM source file is patched:
the passes are injected as an external LLVM project
(`LLVM_EXTERNAL_PROJECTS=Obfuscator` + `LINK_INTO_TOOLS=ON`).

Documentation: <https://anon4you.github.io/ollvm-termux/>

| Termux arch | Target triple | Release artifact |
|---|---|---|
| `aarch64` | `aarch64-linux-android` | `ollvm-termux-r30-aarch64-linux-android.tar.xz` |
| `x86_64` | `x86_64-linux-android` | `ollvm-termux-r30-x86_64-linux-android.tar.xz` |

Artifacts are named and tagged the same way llvm-custom releases are:
release tag `llvm-r30`, tarball `<name>-r<ndk>-<target>.tar.xz`, and a matching
top-level directory inside. Each tree has `bin/`, `lib/clang/21/` and the rest
of the install. Binaries are statically linked against bionic. There is no
`opt` (the llvm-custom NDK build does not ship one); the passes run inside
`clang`.

## Install

Download the tarball for your architecture from
[Releases](https://github.com/Anon4You/ollvm-termux/releases) (`aarch64` shown)
and unpack it:

```bash
tag=llvm-r30
asset=ollvm-termux-r30-aarch64-linux-android.tar.xz
curl -LO "https://github.com/Anon4You/ollvm-termux/releases/download/$tag/$asset"
tar -xJf "$asset"
```

### Use with your custom NDK (drop-in)

The NDK's `clang` and target wrappers all resolve to `clang-21`. Replace that
single binary with the obfuscating one (keep a backup):

```bash
NDK_BIN="$PREFIX/opt/android-ndk/toolchains/llvm/prebuilt/linux-arm64/bin"
cp "$NDK_BIN/clang-21" "$NDK_BIN/clang-21.stock"
cp "ollvm-termux-r30-aarch64-linux-android/bin/clang" "$NDK_BIN/clang-21"
# x86_64 Termux: use linux-x86_64 and the x86_64 tarball.
```

The NDK's resource headers, sysroot and target wrappers are reused, so
`aarch64-linux-android24-clang` now obfuscates like any other build. Restore
with `mv "$NDK_BIN/clang-21.stock" "$NDK_BIN/clang-21"`.

### Use standalone (Termux native)

Keep the unpacked tree anywhere and put its `bin` on `PATH`, passing the sysroot
explicitly (the standalone tree has no NDK sysroot next to it):

```bash
export PATH="$PWD/ollvm-termux-r30-aarch64-linux-android/bin:$PATH"
clang --target=aarch64-linux-android24 --sysroot="$PREFIX" \
      -O2 -mllvm -enable-obfuscation -c ann.c
```

## Use

Annotate the functions you want to protect. Configuration is read from
`llvm.global_annotations`:

```c
#define OBF(spec) __attribute__((annotate("obf: " spec)))

OBF("mba, bcf, split")
int secret(int x) {
    int a = x * 3 + 7;
    for (int i = 0; i < x; i++) a += (i ^ a);
    return a;
}
```

Obfuscation runs during a normal clang compile when `-enable-obfuscation` is
set. It stays annotation-gated; pass a spec to `-obf-all` to apply it to
every defined function instead:

```bash
# Drop-in NDK install:
aarch64-linux-android24-clang -O2 -mllvm -enable-obfuscation -c ann.c
# Same, ignoring annotations:
aarch64-linux-android24-clang -O2 -mllvm -enable-obfuscation \
    -mllvm -obf-all="mba(prob=50), bcf(prob=30)" -c ann.c
# Standalone install:
clang --target=aarch64-linux-android24 --sysroot="$PREFIX" \
      -O2 -mllvm -enable-obfuscation -c ann.c
```

No annotations? Nothing changes — without the flag the pipeline is untouched.

## Passes

| Pass | ID | Description |
|---|---|---|
| Constant encryption | `constenc` | Runtime-opaque materialization of int/FP constants. |
| Mixed Boolean/Arithmetic | `mba` | Rewrites integer expressions as MBA equivalents. |
| Instruction substitution | `substitution` | Replaces instructions with equivalent idioms. |
| Virtual call | `vcall` | Virtualises direct calls via synthetic vtables. |
| Basic block split | `split` | Splits basic blocks to increase graph complexity. |
| Semantic diffusion | `sdiff` | Volatile-slot masking that resists local simplification. |
| Bogus control flow | `bcf` | Opaque predicates and fake edges. |
| CFG flattening | `flattening` | Dispatcher-based control flow. |
| Anti-optimization shield | `shield` | Volatile barriers and opaque identities. |
| Anti-decompiler | `adec` | Indirectbr trampolines, asm junk, pointer aliasing. |
| Code virtualisation | `vm` | Compiles the function body into private bytecode. |

Module-only passes: `fmerge` (function merging) and `strenc` (string
encryption). `vm` conflicts with `flattening`; use one per function.

Pass and config reference: [docs site](https://anon4you.github.io/ollvm-termux/passes.html),
[`docs/USER.md`](docs/USER.md) and [`docs/VM.md`](docs/VM.md).

## Build

Releases are built manually with a `workflow_dispatch` run of
[`.github/workflows/release.yml`](.github/workflows/release.yml), mirroring the
llvm-custom bionic workflow (`version`, `revision`, PGO/MLGO/LTO inputs):

1. Clone pinned `HomuHomu833/llvm-custom` (build recipes + Docker image).
2. Run its bionic build in Docker with llvm-custom's default project set
   (`bolt;clang;clang-tools-extra;lld;polly`), `NDK_VERSION=30`, LTO on,
   PGO/MLGO off, and:

   ```
   -DLLVM_EXTERNAL_PROJECTS=Obfuscator
   -DLLVM_EXTERNAL_OBFUSCATOR_SOURCE_DIR=/work   # this repo
   -DLLVM_OBFUSCATOR_LINK_INTO_TOOLS=ON
   -DAES_STUB_TARGET=<triple><api>
   ```

3. Package `llvm-<target>/` as
   `ollvm-termux-r<ndk>-<target>.tar.xz` and attach it to release `llvm-r<ndk>`
   with `allowUpdates` + `replacesArtifacts` (aarch64 and x86_64 jobs publish to
   the same release).

Local reproduction needs Docker; see the workflow and
[`docs/BUILD.md`](docs/BUILD.md). Do not build on-device: LLVM does not fit in
Termux memory.

## Acknowledgments

- **[xollvm](https://github.com/und3ath/xollvm)** by
  [und3ath](https://github.com/und3ath) — the original LLVM obfuscator pass
  implementation this project ports to LLVM 21. All pass behavior and
  annotation semantics come from xollvm.
- **[llvm-custom](https://github.com/HomuHomu833/llvm-custom)** by
  [HomuHomu833](https://github.com/HomuHomu833) (Homura) — the bionic LLVM build
  system, Docker builder image, source/patch pipeline and release packaging
  style used for every artifact here.
- The [Termux](https://github.com/termux) project and the Android NDK r30
  (LLVM 21) sources, whose toolchain and sysroot make these builds possible.

## License

Apache-2.0 WITH LLVM-exception. See [`LICENSE`](LICENSE).
