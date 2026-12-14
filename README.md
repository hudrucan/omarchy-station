# Omarchy Station

**Your desktop. Your apps. Pick up where you left off.**

An RDP server for [Omarchy](https://omarchy.org/) and Hyprland. Connect from a
Mac, laptop or phone to the desktop you already use. Keep your apps running,
bring files across and make room when you move to a smaller screen.

[![CI](https://github.com/hudrucan/omarchy-station/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hudrucan/omarchy-station/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-a6e8c6)](LICENSE)

[Why Station?](#why-omarchy-station) · [Get started](#get-started) · [Everyday use](#everyday-use) ·
[Configure](#configure) · [Build](#development) ·
[Report an issue](https://github.com/hudrucan/omarchy-station/issues)

**Wide display to portrait. Your windows stay in reach.**

[![A real RDP session with an editor and terminal. The client switches from a wide display to portrait, and both windows move back into the visible work area.](docs/assets/demo.gif)](docs/assets/demo.mp4)

*Typing and a real 1280×720 → 480×760 display change over localhost RDP.
FreeRDP on Linux, with an isolated demo project. GIF: 10 fps preview;
[MP4](docs/assets/demo.mp4) · [Recording details](docs/assets/README.md).*

The command, package and services are still named **`omastation`**. Existing
installations keep their configuration and credentials.

## One desktop, wherever you connect

| What you want to do | What Station handles |
| --- | --- |
| Leave your desk and keep working | Use the same apps and workspaces. Disconnecting locks the desktop and leaves your apps running. |
| Bring a project over from your Mac | Copy files or a whole folder in Finder, then paste into Files on the remote desktop. |
| Move from a large display to a phone | Floating windows on remote outputs move into view and shrink to fit the smaller work area. |
| Type, scroll and move windows | GPU capture and negotiated H.264 encoding, with input processed during hardware encoding waits. |
| Connect before anyone logs in | Optional on-demand login starts or reuses your desktop after authentication. |
| Keep the physical desk private | Remote takeover turns off physical monitors and fences local input; the desktop locks before local access returns. |

Uses the distribution's **stock Hyprland**. Cursor handling lives in the native
plugin; there is no compositor patch to maintain.

## Why Omarchy Station?

**Leave the desk. Keep the workflow.** Station brings remote login, desktop
takeover and window recovery together for Omarchy. Connect after a reboot with
on-demand login configured, bring a project over from your Mac, then switch to
a phone without leaving floating windows beyond the edge of the screen.

[hypr-rdp](https://github.com/MuNeNiCK/hypr-rdp) is a capable alternative for an
existing Hyprland session. Both projects offer hardware H.264, audio, clipboard
sync and file/folder transfers. Station's focus is how those pieces fit into
your everyday desktop.

| For your workflow | Omarchy Station | hypr-rdp |
| --- | --- | --- |
| Connect before the desktop starts | Packaged on-demand login starts or reuses your desktop after authentication | Setup assumes a running Hyprland session; session hooks are available |
| Switch from a large screen to a phone | Repositions and shrinks floating windows into the visible work area | Client-sized headless output; equivalent window recovery is not documented |
| Bring files and folders across | Clipboard file streaming, manually tested with Finder and Windows App on macOS | Bidirectional clipboard file streaming |
| Use AVC444 for detailed text | VA-API encoding when negotiated and supported | Experimental software encoding |
| Maintain across Hyprland updates | Native plugin rebuilds against the installed Hyprland; no compositor patches | Wayland protocols and Hyprland IPC; no native plugin to rebuild |

Choose **Station** for an integrated Omarchy workflow across desk, laptop and
phone. Choose **hypr-rdp** for a general Hyprland server with fewer dependencies
on compositor internals.

*Compared against [hypr-rdp v0.1.8](https://github.com/MuNeNiCK/hypr-rdp/tree/v0.1.8)
on 8 November 2026. This compares documented features and integration;
performance has not been benchmarked head to head.*

**Native RDP, end to end.** Station implements RDP in Zig and integrates with
Hyprland through Wayland and a C++ plugin. It does not run through wayvnc or a
VNC-to-RDP bridge. hypr-rdp is also native RDP, built in Rust on IronRDP.

## Get started

### 1. Install on Omarchy

```sh
git clone https://github.com/hudrucan/omarchy-station.git
cd omarchy-station
./install-omarchy
```

The installer prepares dependencies and the pinned Zig toolchain, then builds
and installs an Arch package through pacman. Installation does not enable remote
access automatically.

The package targets **x86-64 Linux with Hyprland**. GPU acceleration needs
compatible Vulkan and VA-API drivers; OpenH264 provides optional software H.264.

### 2. Enable access to your current desktop

Run these commands from an existing Hyprland session:

```sh
omastation passwd
sudo systemctl enable --now "omastation-helper@$(id -u)"
systemctl --user enable --now omastation
```

Use your Linux login password when saving the RDP credentials.

### 3. Connect

Open an RDP client such as **Windows App** on your Mac or phone. Add this
machine's address, use port **3389**, and sign in with your Linux user name and
password. Connections use TLS, NLA and a PAM password check by default.

If you use UFW, the package includes a profile:

```sh
sudo ufw allow omastation
```

Want to connect before the desktop starts? Follow [on-demand login](docs/login.md).
The desktop and login listeners share the same port; enable one mode at a time.

## Everyday use

### Copy across devices

Copy text or images in your client and paste into a compatible remote app.
For files, copy files or folders in Finder/Explorer, then paste into **Files** on
the remote desktop. Folder contents and empty subfolders are preserved.

File transfers require a client that supports clipboard file streaming. Copied
image content and copied image files use different clipboard formats. Windows
App on macOS is used for manual testing; available formats depend on the client.

### Keep your workspace numbers

Omarchy assigns each monitor a block of ten workspaces. During an RDP session,
each remote output borrows the block of the desk monitor it replaces. **Super + 3**
still opens the same workspace. Omarchy Station returns the blocks when the
desktop moves back to the desk.

Omarchy 4.6.1 stores these assignments in `~/.local/state/omarchy/monitors/workspaces`.
Station also checks the older `omarchy/monitor-workspaces` path under the same
state directory. If you set `XDG_STATE_HOME`, it replaces `~/.local/state`.

### Make a smaller screen usable

Client size, scale and monitor layout are negotiated on connection. After a
display change, floating windows on remote outputs are brought into the work
area and shrunk where they exceed it, including windows on inactive workspaces.

Apps with a larger minimum size keep their top-left corner reachable. Tiled and
fullscreen windows follow Hyprland's layout. When the display grows again,
Station restores windows it shrank as far as the available space allows.
Windows you moved or resized in the meantime keep your changes.

On macOS/iOS clients, **Option/Alt + left drag** moves a window and
**Option/Alt + right drag** resizes it. Hyprland's Super + drag bindings remain
available. Browser tabs use the Linux app's shortcuts: Ctrl + W closes a tab;
Station does not remap Super + W.

### Play games with held keys

By default the client repeats a held key, so typing and Backspace repeat
exactly as fast and as often as on the client. Games, including cloud gaming in
a browser, take each repeat as letting go of the key, so holding WASD stutters.

Game mode keeps a held key down until you release it. Switch between typing and
game mode with a Hyprland binding; an Omarchy notification shows the new mode,
and the mode stays across reconnects:

```lua
-- ~/.config/hypr/bindings.lua
o.bind("SUPER + CTRL + G", "Toggle RDP game key mode", hl.dsp.event("omastation:key-repeat"))
```

`omastation:key-repeat:game` and `omastation:key-repeat:client` set one mode
instead of switching. `--key-repeat game` starts every session in game mode.

### Disconnect and come back

Closing the RDP connection locks the desktop without logging you out. Your apps
stay open for the next connection. This does not prevent the machine from
sleeping, rebooting or being logged out separately.

Audio playback, microphone, redirected drives, RemoteApp, touch and pen are also
supported where the client provides them. Graphics and clipboard capabilities
are negotiated per connection.

## Configure

`omastation --help` lists server options. The packaged desktop service runs
`omastation --desktop`; the optional login service runs `omastation --login`.

| Option | What it controls |
| --- | --- |
| `--no-headless-lock` | Skip the default startup lock when no physical monitor is lit. |
| `--lock-at-start` | Lock the desktop before listening even when a monitor is lit, including a dummy display. |
| `--frame-interval 16` | Target 16 ms between frames; default is 31 ms. Actual rate depends on encoding, client and connection. |
| `--no-gpu-capture` | Use shared-memory capture and CPU change detection for troubleshooting. |
| `--h264-encoder auto\|vaapi\|software` | Select automatic, VA-API hardware or OpenH264 software encoding. |
| `--codecs LIST` | Choose a comma-separated list of graphics codecs, `all` (default) or `none`. Use `--codecs avc444` to offer AVC444 even when an AVC client doesn't request it. |
| `--audio-quality dynamic\|medium\|high` | Set the highest playback quality a client may request. Default is `dynamic`. |
| `--audio-max-bandwidth <bytes/s>` | Cap the bandwidth estimate for dynamic audio. Lower the default of 176400 for slow links. |
| `--key-repeat client\|game` | Start with typed key repeat (default) or game mode, where held keys stay down. A binding to `hl.dsp.event("omastation:key-repeat")` switches between them live. |
| `--alt-drag auto\|on\|off` | Control Option/Alt mouse bindings; automatic for macOS/iOS clients. |

The startup lock applies to an existing desktop. With `--login`, the listener
can start before the desktop exists, so both startup lock flags are ignored.
Neither flag changes locking on disconnect.

To use server flags in a packaged service, run
`systemctl --user edit omastation` or `systemctl --user edit omastation-login`.
Clear the inherited `ExecStart` before adding a replacement; keep the appropriate
`--desktop` or `--login` mode and any existing custom flags. Restarting the
listener disconnects the current RDP client.

<details>
<summary><strong>Graphics and cursors</strong></summary>

Desktop capture uses DMA-BUF and Vulkan when supported, with shared-memory
fallback. Changes are detected on the GPU. Eligible H.264 updates write selected
blocks directly into the encoder's NV12 surfaces; other updates read back the
pixels they need. VA-API supports AVC420/AVC444, while OpenH264 software encoding
supports AVC420. The client must negotiate the corresponding codec.

The Hyprland plugin draws theme and application cursors into Wayland cursor
capture images so the RDP client can draw the pointer locally. If capture
returns an empty image, Station asks the plugin for a CPU bitmap over IPC.
These snapshots are limited to 256×256 pixels and unchanged images are cached.
If neither path provides an image, Station paints the pointer into desktop
frames and sends a transparent client pointer to avoid a double cursor.

</details>

## Update and troubleshoot

From your checkout:

```sh
git pull --ff-only
./install-omarchy
```

The native plugin is compiled against the installed Hyprland headers and build
ID. Its package hook rebuilds it after Hyprland upgrades. Log out and back in
after an upgrade so the running compositor matches the installed files.

<details>
<summary><strong>Service logs and graphics troubleshooting</strong></summary>

```sh
journalctl --user -u omastation
journalctl -u "omastation-helper@$(id -u)"
```

For on-demand login, use `journalctl --user -u omastation-login`.
For graphics problems, compare a connection with `--no-gpu-capture` and include
the relevant service log in your report.

</details>

## Development

The server is written in Zig, with a C++ Hyprland plugin. Build commands live at
the repository root. Generated files stay outside the source checkout:

| Files | Location |
| --- | --- |
| Builds and build caches | `~/.cache/omastation` |
| Built packages | `~/.local/share/omastation/packages` |

```sh
mise trust
mise install
make build
make check
```

`make build` builds the server. `make check` also compiles the plugin for the
installed Hyprland, checks Zig formatting and shell syntax, and runs Zig unit
tests and desktop-start integration tests without changing live services.
Use `zig build test-nested` for floating-window recovery and `make test-cursor`
for the isolated cursor test. To inspect Wayland cursor images directly, run
`zig build cursorprobe -- --output NAME` against a nested compositor.

See [building and packaging](docs/build.md) for dependencies, cache locations and
commands. `make package` includes current source changes without requiring a
commit; `make install` installs the resulting package.

## Contributing and credits

[Open an issue](https://github.com/hudrucan/omarchy-station/issues) with your Station
package version, Omarchy/Hyprland and RDP client versions, reproduction steps,
and relevant logs with private information removed. Focused pull requests are
welcome. Run `make check` before submitting code; display and client changes
also need a live session check.

Omarchy Station is developed from
[realazizk/omastation](https://github.com/realazizk/omastation), including its
Vulkan capture and H.264 pipeline. Fork additions include on-demand login,
macOS clipboard file/folder support, input servicing during hardware encode
waits, floating-window recovery, stock-Hyprland cursor handling and the external
build/package workflow.

[MIT license](LICENSE). Original copyright notices are retained.
