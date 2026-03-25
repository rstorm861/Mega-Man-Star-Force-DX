# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is **Mega Man Star Force DX**, a ROM hack / mod for the Nintendo DS game "Mega Man Star Force 1". It is a game modification build system (not a web application or service). The build system produces a patched `.nds` ROM file by extracting, modifying, and reassembling NDS ROM files. See `README.md` for full details.

### Build system

- The build is orchestrated by `make.bat` (Windows batch script, ~1600 lines) and `gfx.bat` (graphics pipeline).
- The official build target is **Windows 10+**. On Linux, tools run via native Linux builds or Mono (.NET executables).
- There are **no automated tests, no linter, and no CI/CD pipeline** in this project.

### Tools installed in the dev environment

Linux-native builds of the required third-party tools are installed in `tools/`:
- `tools/armips` — ARM assembler (built from [Kingcom/armips](https://github.com/Kingcom/armips))
- `tools/ndstool` — NDS ROM tool (built from [devkitPro/ndstool](https://github.com/devkitPro/ndstool))
- `tools/blz` — BLZ compression (built from [Midnoclose/nintendo-compressors](https://github.com/Midnoclose/nintendo-compressors))
- `tools/lzss` — LZSS compression (same source)

The included .NET tools (`PixelPet.exe`, `TextPet.exe`, `sfarctool.exe`) run via **Mono** on Linux.

### Python dependency

- `sound.py` and `texture.py` require the `ndspy` library (`pip install ndspy`).
- Both scripts are invoked during the build to process NDS sound archives and 3D model textures.

### Key caveat: ROM files required for full build

A full build requires 5 copyrighted NDS ROM files placed in `_rom/` (see `_rom/roms_go_here.txt`). These are not included in the repository and cannot be distributed. Without them, the build (`make.bat`) will fail at the "Extracting ROMs" step.

### Running tools on Linux

- **armips**: `./tools/armips <file.asm>` (native Linux binary)
- **ndstool**: `./tools/ndstool [options]` (native Linux binary)
- **blz/lzss**: `./tools/blz` / `./tools/lzss` (native Linux binaries)
- **PixelPet**: `mono tools/PixelPet.exe [args]`
- **TextPet**: `mono tools/TextPet.exe [args]`
- **sfarctool**: `mono tools/sfarctool.exe [args]`
- **Python scripts**: `python3 sound.py <temp_dir>` / `python3 texture.py <temp_dir>`

### Important notes

- The `make.bat` script uses Windows-style paths (`\` separators). It cannot run natively on Linux without adaptation or Wine.
- The `.gitignore` excludes `tools/*.exe` and `tools/*.dll` (except the included .NET ones), and all of `_rom/*` except the placeholder text.
- There is no `package.json`, `requirements.txt`, `Makefile`, or standard dependency management file in the repo.
