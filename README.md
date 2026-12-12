# Stockfish — corresponding source for the Chess app

The Android app **Chess** (package `com.walyong.chess`, by Happy Piece) ships an unmodified
[Stockfish](https://github.com/official-stockfish/Stockfish) as `lib/arm64-v8a/libstockfish.so`.
Stockfish is free software under the GNU General Public License version 3 ([COPYING](COPYING)).
This repository keeps a copy of everything needed to rebuild each binary the app has shipped.

| Release | Stockfish | Files |
|---|---|---|
| **[sf_19](../../releases/tag/sf_19)** (current) | 19 | `Stockfish-sf_19.tar.gz`, `nn-1a298aa575a0.nnue`, `build_stockfish.sh`, `README.txt`, `SHA256SUMS` |
| [sf_18](../../releases/tag/sf_18) | 18 | `Stockfish-sf_18.tar.gz`, `nn-c288c895ea92.nnue`, `nn-37f18f62d772.nnue`, `build_stockfish.sh`, `README.txt`, `SHA256SUMS` |

The tarballs are the official tag archives
(`https://github.com/official-stockfish/Stockfish/archive/refs/tags/<tag>.tar.gz`), and the
`.nnue` files are the neural networks embedded in the binary.

## Build (Linux)

Put a release's files in one folder, then:

```bash
bash build_stockfish.sh --ndk /path/to/android-ndk-r28c --source <that folder>
```

It runs, inside the unpacked source, with Android NDK r28c (28.2.13676358):

```bash
make build ARCH=armv8 COMP=ndk EXTRALDFLAGS=-Wl,-z,max-page-size=16384
llvm-strip stockfish
```

Upstream: <https://github.com/official-stockfish/Stockfish> · networks: <https://github.com/official-stockfish/networks>
