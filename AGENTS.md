# AGENTS.md

## Overview

This is the source code for **Mega Man Star Force DX**, a ROM hack / enhancement patch for the Nintendo DS game "Mega Man Star Force." It combines content from multiple NDS ROM versions (Pegasus, Leo, Dragon, plus assets from MMSF2 and MMSF3) into a single enhanced ROM.

The project is **not** a web application or service. It is an offline build pipeline that produces a patched NDS ROM file.

## Cursor Cloud specific instructions

### Build system

The original build system uses `make.bat` (Windows batch script). A full build requires copyrighted NDS ROM files placed in `_rom/` (see `_rom/roms_go_here.txt`) and Windows-only `.exe` tools in `tools/` (see `tools/tools_go_here.txt`). Full ROM builds cannot be completed on Linux without porting `make.bat` to a shell script.

### Installed Linux-native tools

The following tools are built from source and available system-wide (no need to reinstall):

- **armips** (`/usr/local/bin/armips`) — ARM assembler v0.11.0, built from https://github.com/Kingcom/armips
- **ndstool** (`/usr/local/bin/ndstool`) — NDS ROM extraction/rebuild v2.3.1, built from https://github.com/devkitPro/ndstool
- **ndspy_codeCompression** / **ndspy_lz10** (in `~/.local/bin/`) — BLZ and LZ10 compression equivalents, installed via `pip install ndspy`. Requires `PATH` to include `$HOME/.local/bin`.

### Python environment

- Python 3 with `ndspy` package installed (provides NDS sound/texture/compression manipulation).
- `sound.py` — Manipulates NDS sound archives (SDAT), requires `ndspy`. Takes a temp directory as `sys.argv[1]`.
- `texture.py` — Splits/merges NDS model+texture files using `struct`. Takes a temp directory as `sys.argv[1]`.

### Key caveats

- The full build (`make.bat`) requires 5 copyrighted NDS ROM files that are **not** included in the repository and cannot be provided by the agent.
- The `.exe` tools in `tools/` (PixelPet, TextPet, SFArcTool) are Windows-only. On Linux, these would need Wine to run.
- The build scripts (`make.bat`, `gfx.bat`) are Windows batch files. A Linux build would require porting these scripts.
- For development/code review purposes, the Python scripts and ARM assembly files can be validated without the ROMs.
- Ensure `$HOME/.local/bin` is on `PATH` for ndspy CLI tools.

### Linting and validation

- Python: `python3 -m py_compile sound.py` and `python3 -m py_compile texture.py`
- Assembly: `armips` can parse `.asm` files (requires a valid NDS ROM context for full assembly)
- No automated test suite exists in this repository.
