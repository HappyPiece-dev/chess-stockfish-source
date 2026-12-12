# Stockfish 18 — corresponding source for the Chess app

The Android app **Chess** (package `com.walyong.chess`, by Happy Piece) ships an unmodified
[Stockfish](https://github.com/official-stockfish/Stockfish) 18 as `lib/arm64-v8a/libstockfish.so`.
Stockfish is free software under the GNU General Public License version 3 ([COPYING](COPYING)).
This repository keeps a copy of everything needed to rebuild that binary.

The files are attached to the release **[sf_18](../../releases/tag/sf_18)**:

| File | What it is |
|---|---|
| `Stockfish-sf_18.tar.gz` | Official source, tag `sf_18` ([upstream archive](https://github.com/official-stockfish/Stockfish/archive/refs/tags/sf_18.tar.gz)) |
| `nn-c288c895ea92.nnue` | Neural network embedded in the binary (big) |
| `nn-37f18f62d772.nnue` | Neural network embedded in the binary (small) |
| `build_stockfish.sh` | The build script |
| `README.txt` | Build notes |
| `SHA256SUMS` | Checksums of the files above |

## Build (Linux)

```bash
bash build_stockfish.sh --ndk /path/to/android-ndk-r28c --source <folder with the files above>
```

It runs, inside the unpacked source, with Android NDK r28c (28.2.13676358):

```bash
make build ARCH=armv8 COMP=ndk EXTRALDFLAGS=-Wl,-z,max-page-size=16384
llvm-strip stockfish
```

Upstream: <https://github.com/official-stockfish/Stockfish> · networks: <https://github.com/official-stockfish/networks>
