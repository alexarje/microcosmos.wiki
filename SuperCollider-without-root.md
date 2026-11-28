`sc/sc-env.sh` makes `sclang` and `scsynth` available without a system install or root access.

Source it before running any SC script by hand:

    source sc/sc-env.sh

`sc/run.sh`, `sc/test/run.sh` and `sc/test/smoke.sh` already do this.

## What the script does

It prefers a system SuperCollider install when one is on `PATH`, and otherwise falls back to a local unpacked copy under `tools/sc/`, adding it to `PATH`, `LD_LIBRARY_PATH` and `SC_PLUGIN_PATH`.

It also exports:

- `MICROCOSMOS_ROOT`, the repository root.
- `QT_QPA_PLATFORM=offscreen`, a headless GUI backend for sclang's Qt.
- `mc_write_sclang_conf`, a shell function that writes an `sclang_conf.yaml` including `sc/lib` plus whatever local class-library paths are in use.

## The local build under `tools/sc/`

`tools/sc/` (git-ignored) holds a local, non-root SuperCollider build. It is assembled by downloading `.deb` packages and unpacking them with `dpkg -x`, with no install and no root, rather than installing them system-wide:

- Ubuntu packages `supercollider-common`, `supercollider-language`, `supercollider-server`, `libscsynth1t64`, `sc3-plugins-server`, `sc3-plugins-language`, `pipewire-jack` and `libstk-4.6.2`, fetched with `apt-get download`.
- A handful of Qt/media libraries sclang links against that are not on Ubuntu's minimal image: `libqt5webenginewidgets5`, `libqt5webenginecore5`, `libicu72`, `libjpeg62-turbo`, `libvpx7`, `libre2-9`, fetched from Debian bookworm at deb.debian.org (Ubuntu's own repos don't carry these versions).
- `tools/sc/plugins-scsynth/` is a directory of symlinks into the unpacked plugin tree, one per plugin except the `*_supernova.so` variants (scsynth, not supernova, is what's run here) and the `Stk*` UGens (their `libstk` dependency is unpacked but not always resolvable at the plugin's expected path). `SC_PLUGIN_PATH` points at this directory so scsynth only loads the plugins that work.
