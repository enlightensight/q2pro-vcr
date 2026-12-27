# Q2PRO VCR / CCTV Effect

A found-footage screen effect for Quake II. It adds a worn VHS tape or security camera look to [Q2PRO](http://skuller.net/q2pro/), an enhanced Quake II client: noise, faded color, tracking lines, screen shake, a REC indicator and a 2007 timestamp.

This repository holds the full modified Q2PRO source and a ready-built Windows client. The effect uses fixed-function OpenGL, so it needs no shaders or texture files.

## You need your own copy of Quake II

Game data (`pak0.pak`, maps, models, sounds, textures) is **not included**, because it is not free to share. Use the files from your own copy of the game.

## Run it (Windows)

1. Copy everything in `Client_Package/` into your Quake II folder, including its `baseq2` folder.
2. Run `q2pro_update.exe`.
3. Press `` ` `` to open the console and type `map demo1` (demo data) or `map base1` (full game).

The effect is on by default. If a DLL is reported missing, see [Client_Package/README_INSTALL.txt](Client_Package/README_INSTALL.txt).

## What you will see

The effect repeats every 50 seconds:

| Time | Event |
|---|---|
| Always | Slight color fade, film grain, white noise dots |
| 10 s | One tracking line scrolls down the screen (about 5 seconds) |
| 20 s | Screen shake (2 seconds) |
| 30 s | Burst of extra noise dots (2 seconds) |
| 40 s | 50% black and white (2 seconds) |

## Console settings

| Setting | What it does | Default |
|---|---|---|
| `vcr_enabled` | Effect on (`1`) or off (`0`) | `1` |
| `vcr_mode` | `0` = VCR: REC, battery and timestamp. `1` = CCTV: timestamp only | `0` |
| `vcr_quality` | `0` low, `1` medium, `2` high | `2` |
| `vcr_tracking_lines` | Tracking line | `1` |
| `vcr_timestamp` | Date and time. The year always shows 2007 | `1` |
| `vcr_rec_indicator` | Blinking REC (VCR mode) | `1` |

Finer values, such as shake strength and dot count, are constants in `vcr_effect.h` and need a rebuild.

## Build from source

Run these inside `full project/`.

**Windows**, in an MSYS2 MinGW32 shell:

```bash
bash build_x86.sh
```

**Linux, cross-compiling for Windows** with llvm-mingw. Set the compiler path at the top of the script first:

```bash
bash build_linux_cross.sh
```

See `full project/INSTALL` for dependencies and other platforms.

## Where the code is

| Path | What it is |
|---|---|
| `full project/src/refresh/gl/vcr_effect.c`, `.h` | The effect |
| `full project/src/refresh/gl/main.c` | Where the renderer calls it |
| `full project/Makefile` | Adds the effect to the build |
| `Vcr codes/` | Copy of the two effect files, for adding to another Q2PRO tree |
| `Client_Package/` | Built Windows client and the DLLs it needs |

## License

[GPL-2.0](LICENSE), the license of Quake II's source code and Q2PRO. You can use, change and sell this software, including commercially. If you distribute it, you must also provide your source code under the GPL.

The DLLs in `Client_Package/` (zlib, libpng, libjpeg and the GCC runtime) keep their own licenses.

Quake II is a trademark of its owner. This project is not affiliated with id Software or Bethesda.

## Credits

- VCR/CCTV effect: **enlightensight**
- Q2PRO: Andrey Nazarov and contributors
- Quake II: id Software
