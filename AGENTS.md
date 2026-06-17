# AGENTS.md

## Cursor Cloud specific instructions

Godot Engine is a C++ game engine built with **SCons** (Python). The build produces the
editor binary in `bin/`. There is no separate test executable — the unit tests are compiled
into the engine binary and run via `--test`.

### Toolchain / PATH
- `scons` and the Python lint tools are installed with `pip --user` into `~/.local/bin`,
  which is already on the **login** shell PATH. In a non-login shell, prefix commands with
  `export PATH="$HOME/.local/bin:$PATH"` if `scons` is not found.
- System build libraries (`pkg-config`, X11/Xcursor/Xinerama/Xi/XRandr, Mesa GL/GLU,
  ALSA, PulseAudio, udev, Wayland, libxkbcommon dev packages, `mesa-vulkan-drivers`) are
  installed in the VM image. They are NOT reinstalled by the startup update script.

### Build (development)
```
scons platform=linuxbsd target=editor dev_build=yes scu_build=yes tests=yes -j$(nproc)
```
- `scu_build=yes` (single compilation units) makes the first build dramatically faster
  (~7 min on 4 cores); incremental rebuilds are fast.
- `tests=yes` is required for `--test` to work.
- Output binary: `bin/godot.linuxbsd.editor.dev.x86_64` (suffix changes with flags, e.g. drop
  `.dev` without `dev_build=yes`). Confirm the exact name with `ls bin/` after building.

### Run unit tests
```
./bin/godot.linuxbsd.editor.dev.x86_64 --headless --test --force-colors
```
The `ERROR:` / `WARNING:` lines printed during the run are **intentional** (tests exercise
error paths). Success is the final doctest `Status: SUCCESS!` summary.

### Run the engine / a project
- Headless project run: `./bin/godot.linuxbsd.editor.dev.x86_64 --headless --path <project_dir>`
- Editor GUI: renders on `DISPLAY=:1` via Mesa **llvmpipe** software OpenGL. There is no GPU,
  so prefer the `gl_compatibility` renderer; Vulkan/Forward+ rendering may be unavailable.
  Audio has no sound card and falls back to the dummy driver (the ALSA errors are harmless).

### Lint
The repo uses pre-commit hooks (CI runs them via `prek`). The most useful direct checks:
- Python: `ruff check .` and `ruff format --check .`
- C++ formatting: `clang-format` (pinned to v21 in `.pre-commit-config.yaml`)
- Full hook set: `pre-commit run --all-files` (downloads hook environments; needs network).
