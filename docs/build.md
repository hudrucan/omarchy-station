# Building and packaging

The Makefile is the common entry point for local development, the installer and
CI. `build.zig` defines server compilation, Wayland protocol generation and Zig
tests. `plugin/build.sh` defines native plugin compilation and is also installed
for the Hyprland package hook. `PKGBUILD` calls these build steps and stages the
system files; it never downloads or installs a compiler.

## Dependencies

On Omarchy, `./install-omarchy` installs dependencies and the built package. To
prepare a development machine without installing Omarchy Station:

```sh
omarchy pkg add \
  base-devel mise python hyprland uwsm jq openssl pam libva \
  mesa vulkan-headers vulkan-icd-loader openh264 \
  libxkbcommon opus libfdk-aac gsm fuse3 libpipewire
mise trust
mise install
```

On Arch without Omarchy, install the same dependency list through pacman.
`mise.toml` pins Zig; `build.zig.zon` declares the minimum supported version and
the server version. The compiler lives in mise's shared installation directory,
not in a package build tree. There is no compiler download during `make build`.

Vulkan and OpenH264 headers are needed to build even when a particular machine
uses shared-memory capture or VA-API encoding. OpenH264's library is loaded at
runtime when software H.264 is selected. Install the appropriate Vulkan and
VA-API drivers for your GPU to use hardware acceleration.

## Commands

| Command | Work performed |
| --- | --- |
| `make build` | Build the server in ReleaseSafe mode |
| `make plugin` | Build the native plugin against installed Hyprland |
| `make check` | Build server/plugin, check formatting and shell syntax, run Zig and Python tests |
| `make bench` | Run the short CPU benchmark; set `BENCH_ARGS` for a longer run |
| `make test-capture` | Run the upstream DMA-BUF capture benchmark on an isolated `BASE` output |
| `zig build test-nested` or `make test-window-fit` | Exercise floating-window recovery in a temporary nested compositor |
| `zig build cursorprobe -- --output NAME` | Inspect cursor images on the named Wayland output |
| `make test-cursor` | Check theme/app cursor snapshots and visibility on an isolated compositor |
| `make package` | Snapshot the working tree and build an Arch package |
| `make install` | Build the package and install it through makepkg/pacman |
| `make clean` | Remove development build outputs and the local Zig cache |

The native plugin is rebuilt when its target is requested so changes to installed
Hyprland headers and its build ID cannot leave a stale plugin. Normal server
builds do not compile the plugin. Hyprland itself is supplied by the distribution;
Omarchy Station does not build or replace it.

The checks use fake desktop-start commands and a fake compositor where applicable.
They do not enable units, change login settings or establish a real remote desktop
session. A successful check is not a live client compatibility or display-isolation
test.

The [GitHub Actions workflow](../.github/workflows/ci.yml) runs on pushes to
`main`, pull requests and manual dispatch. It uses the pinned Zig toolchain for
formatting checks, checks shell syntax and runs the Python desktop-start
contract tests. CI does not compile the server/plugin or run benchmarks; run
`make check` locally before submitting code. GPU capture, window-fit and cursor
tests remain separate because they need a compositor session.

The graphics log counts input events serviced during bounded VA-API waits.
Graphics/control PDUs remain ordered with input. GPU capture and masked NV12
conversion use the upstream Vulkan pipeline; `--no-gpu-capture` selects SHM.
`present->flush` p50/p95 retains the latest 512 valid samples per log interval,
measuring presentation to local socket flush, excluding network/client decoding.

`make test-capture` runs the upstream `capbench` with GPU/CPU diff verification
against a separate compositor's moving output named `BASE`.
Set its `WAYLAND_DISPLAY` and `XDG_RUNTIME_DIR`; the command
uses the same external build directory as `make build`. It is separate from
`make check` and must not be pointed at a personal desktop.

Run `zig build test-nested` from a Wayland session with Hyprland and Quickshell
installed. The test skips if `WAYLAND_DISPLAY` or `XDG_RUNTIME_DIR` is missing.
`make test-window-fit` runs the same step with the Makefile's Zig and cache settings.
The nested desktop shrinks to portrait, then grows to a larger display at
fractional scale. The test checks inactive workspaces, application minimum
sizes, restoration of windows Station shrank, and a window spanning two RDP
outputs. Windows moved by the user or on the physical desktop stay in place.

`make test-cursor` builds the plugin and loads it only into a temporary nested
Hyprland. It verifies actual theme and Wayland application cursor pixels, shape
changes, cached snapshots, hiding and recovery without a compositor patch. It
has the same Hyprland/Quickshell requirements and does not reload the live plugin.


To inspect the plugin's cursor capture before IPC fallback, point
`WAYLAND_DISPLAY` and `XDG_RUNTIME_DIR` at a nested compositor with the plugin
loaded. Replace `NAME` with its output name and move the pointer between apps
while the probe runs.

```sh
zig build cursorprobe -- --output NAME --seconds 15
```

Look for a `shape` image when the cursor changes. The probe prints the size,
hotspot and pixel hash. Add `--dump DIR` to save PAM images. If capture is
empty, the RDP session can still obtain CPU snapshots through
`omastation-cursor-image`. The probe only observes Wayland capture.

For fewer parallel jobs or another build location:

```sh
make check JOBS=2
make build BUILD_DIR=/path/to/build
make build ZIG=/path/to/zig OPTIMIZE=Debug
```

## Files outside the checkout

| Data | Default location |
| --- | --- |
| Development build cache | `~/.cache/omastation/build/zig-cache` |
| Development executable | `~/.cache/omastation/build/out/bin/omastation` |
| Development plugin | `~/.cache/omastation/build/out/lib/omastation-plugin.so` |
| Shared Zig cache | `~/.cache/zig` |
| Package source snapshots/downloads | `~/.cache/omastation/sources` |
| makepkg source, build and staging directories | `~/.cache/omastation/makepkg` |
| Package log destination (with makepkg `--log`) | `~/.cache/omastation/logs` |
| Built packages | `~/.local/share/omastation/packages` |

`XDG_CACHE_HOME` and `XDG_DATA_HOME` replace the corresponding default roots.
`BUILD_DIR`, `ZIG_GLOBAL_CACHE_DIR`, `BUILDDIR`, `SRCDEST`, `PKGDEST` and `LOGDEST`
can be overridden. Keep build directories in a stable location to retain
incremental build state. `make clean` leaves the shared toolchain/global cache,
makepkg work trees, source archives and finished packages intact.

Renaming or moving the checkout keeps these directories and the shared Zig
installation. Package builds still extract into the same `omastation` source
directory under makepkg. Direct development builds may recompile project units
once because their source paths changed, then reuse the new cache entries.

## Packaging the working tree

`make package` creates `omastation.tar` from the current checkout, excluding Git
metadata and ignored files, then gives the snapshot to makepkg. This includes
uncommitted and new source files.

The archive is extracted in the external makepkg directory. Its server and plugin
are built through the same Makefile, using the pinned compiler supplied on PATH.
The output keeps DWARF information for crash backtraces. Package metadata and
system integration live under `packaging/omastation/`.

Package names use the version from `build.zig.zon` and `pkgrel` from `PKGBUILD`.
Repeated development builds replace the same package filename; retain a copy
elsewhere if you need that exact build for rollback. Do not run two package builds
against the same source/build directories concurrently.
