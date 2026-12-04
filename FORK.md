# Fork changes

This is my fork of [OpenDeck](https://github.com/nekename/OpenDeck), set up for a
Mars Gaming MSD-Pro. The changes sit on `main`, on top of upstream. This file
lists each one, why it's there, and what to watch for when rebasing onto a new
upstream release. In the code, each change is marked with a `FORK DEVIATION`
comment.

## Building

On Linux, `docker/build.sh` builds the `.deb` in a container, so the host needs
no Rust, Deno or webkit development packages. Install it over the stock package
(pick the newest `.deb`, older builds stay in the same folder):

```sh
sudo apt install --reinstall ./src-tauri/target/release/bundle/deb/opendeck_<version>_amd64.deb
```

`--reinstall` is needed because the fork keeps upstream's version number. If you
want to tell them apart in `dpkg -l`, bump `version` in `src-tauri/Cargo.toml`
before building. As long as no OpenDeck apt repository is configured, `apt
upgrade` won't replace it with an upstream build.

On Windows, `scripts/build-windows.ps1` builds natively (it needs Rust, the MSVC
build tools and Deno). With `-Install` it also installs the NSIS bundle
silently, without a desktop shortcut, and restarts OpenDeck into the tray.

## 1. Any plugin can switch profiles

**File:** `src-tauri/src/events/inbound/mod.rs`

Upstream only lets the bundled Starter Pack send `switchProfile`. I took
`InboundEventType::SwitchProfile(_)` out of that check, so any plugin can change
the selected profile. `DeviceBrightness` is still restricted.

A key holds one action, and a plugin can only set images on its own actions.
With the restriction in place, a key can show live state from a plugin or open a
profile page, but not both. I want status keys that do both.

**Upstream:** rejected on purpose in
[PR #409](https://github.com/nekename/OpenDeck/pull/409):

> This event is indeed only for plugin-supplied profiles. OpenDeck has its own
> internal event that is currently limited to use by the Starter Pack only in
> order to prevent third-party plugins causing unexpected behaviour. I don't
> believe that switching between the user's own profiles without a clear
> indicator of what caused the switch will ever be a good UX.

This change uses OpenDeck's internal event. Elgato's `switchToProfile`, which is
meant for plugin-supplied profiles, means the same as before.

**Rebasing:** if upstream reworks the check in `process_incoming_message`,
remove `SwitchProfile` from whatever replaces it.

## 2. Maximum JPEG quality for device images

**Files:** `src-tauri/src/events/outbound/devices.rs`, `src/lib/rendererHelper.ts`

Dial strip images were encoded at the `image` crate's default JPEG quality of
75, and key images at the browser's `toDataURL` default. mirajazz then
re-encodes both at 90 on the way to the panel. So every image was compressed
twice, and on the strips the first pass was bad enough to show as ringing around
the numbers. Both are now encoded at maximum quality, which leaves mirajazz's
pass as the only real loss.

Lossless isn't an option: opendeck-akp05 only accepts JPEG (`handle_set_image`
checks the mime type). mirajazz can send BMP, but that would need an akp05 fork
as well, and a raw 112x112 BMP is 37 KB, far over the firmware's 10 KB buffer.

## 3. Render at the panel's native resolution

**Files:** `vendor/streamdeck-strip-render/src/render.rs`, `src-tauri/Cargo.toml`
(`[patch]`), `src-tauri/src/encoder_layouts.rs`, `src/components/DeviceView.svelte`

The dial strip and the keys were resampled by a non-integer factor on the way to
the panel, which makes curves and diagonals visibly wavy:

| surface | canvas | panel | factor |
| --- | --- | --- | --- |
| dial strip | 200x100 (Elgato SD+ segment) | 176x112 | 0.88 x / 1.12 y |
| keys | 144x144 | 112x112 | 0.78 |

mirajazz resizes with `resize_exact`, so giving each canvas the panel's size
turns that into a no-op.

- The strip canvas lives in `streamdeck-strip-render`, a git dependency. I
  vendored it at the locked rev (23fa1399), changed `CANVAS_W`/`CANVAS_H` to
  176x112 and wired it in with a Cargo `[patch]`. It supersamples 4x internally,
  so it renders at 704x448 and lands exactly on the panel's pixels.
- `encoder_layouts.rs` has two 200x100 fallbacks, both changed to match.
- Keys: `DeviceView.svelte` uses 112 for plugin devices. Elgato devices stay at
  144, which halves cleanly to their 72px keys.

**Downside:** Elgato's built-in `$A0`/`$B1` encoder layouts assume a 200x100
canvas and come out wrong on this build. That doesn't matter for me (no Elgato
hardware, and my dial plugins use their own full-canvas layout), but it's why
this can't go upstream as it is. A proper fix would make the canvas size per
device.

## 4. Log encoder layout failures

**Files:** `src-tauri/src/store/profiles.rs`, `src-tauri/src/events/frontend/instances.rs`

Upstream calls `initialise_encoder_layout` with `let _ =`, so errors disappear.
`layout_parsed` stays `None`, and every later `setFeedback` fails with just
"Layout is not loaded" and no hint why. Both call sites now log the error as a
warning.

**Upstream:** not proposed yet. It changes no behaviour, so it would be an easy
PR.

## 5. Start hidden on Linux without flashing the window

**Files:** `src-tauri/tauri.linux.conf.json`, `src-tauri/src/main.rs`

Upstream creates the window visible on Linux and, with `--hide`, hides it again
in `setup`. In between, the window is mapped, so every start flashes an OpenDeck
entry in the taskbar. I restart OpenDeck on every resume, so I saw that a lot.
Windows already gets this right: `tauri.windows.conf.json` creates the window
with `"visible": false`, and `setup` only shows it without `--hide`. Linux now
does the same. `tauri.linux.conf.json` holds a full copy of the window block
from `tauri.conf.json`, because platform configs are JSON merge patches and
arrays are replaced, not merged.

**Upstream:** not proposed yet. Windows already works this way, so it would be
an easy PR.

**Rebasing:** if the window block in `tauri.conf.json` changes, copy the change
into `tauri.linux.conf.json`.

## 6. Pass plugin-rendered JPEG keys through untouched

**File:** `src/lib/rendererHelper.ts` (end of `renderImage`)

Normally a key image goes from the plugin to the frontend canvas, where the
browser draws the SVG and encodes a JPEG, and from there to the device. My
plugins render their keys themselves with resvg (the same renderer and Noto Sans
as the strip renderer), at the panel's native 112x112, and send a JPEG. They
also check its size with the same encoder the device plugin uses. If a key's
image is such a JPEG and nothing gets drawn over it (no title, ok/alert mark,
press shrink, rotation, scaling or background colour), the frontend sends the
plugin's bytes to `update_image` instead of the canvas.

Drawing a key with a browser is overkill, its fonts differ from the strip
renderer's, and nothing on that path knew how big the result would be. That
matters because the panel's firmware cuts off, and can hang on, images over
about 10 KB. The canvas still draws the key in OpenDeck's own window.

**Rebasing:** re-apply at the `update_image` call at the end of `renderImage`.

## 7. Send those keys from the backend

**File:** `src-tauri/src/events/frontend/instances.rs` (`update_state`,
`passthrough_image`)

Even with 6, a key image only reached the device after the frontend had rendered
the key: plugin → backend → `update_state` event → WebView →
`invoke("update_image")` → backend → device plugin. So the WebView sat in the
path of every key update. Now `update_state` sends a key that qualifies for 6 (a
JPEG data URL with no title, scaling, background colour or rotation) to the
device itself, for the selected profile only. With the window open, the frontend
sends the same bytes again a moment later. That's one redundant write of about
8 KB, only while the window is open, and not worth avoiding.

Dial strips work the same way. The frontend used to render each encoder and call
`update_image`, which builds the strip from the layout and feedback in Rust.
Without a window (see 8), `update_state` makes that call itself. With the window
open the frontend still does, so strips aren't sent twice.

This keeps keys updating whatever the WebView is doing, which is what makes 8
possible.

Until 2026-12-02 there was also a filter that dropped a key image identical to
one sent to that key in the last 2 s, to avoid that double write. It didn't know
when the panel had been cleared in between, so a quick switch to another profile
and back could leave a key blank. I removed it.

**Rebasing:** re-apply in `update_state`, and keep `passthrough_image` in line
with the condition in 6.

## 8. Drop the WebView while OpenDeck is in the tray (Windows, Linux)

**Files:** `src-tauri/src/main.rs` (`show_window`, `hide_window`, setup, tray,
`RunEvent::ExitRequested`), `application_watcher.rs`,
`events/frontend/{instances,mod,profiles}.rs`, `events/inbound/misc.rs`,
`events/inbound/devices.rs`

Hiding the window now destroys it, and starting with `--hide` never creates one.
Showing it (tray click, Show, or a second launch) builds it again from the app
config. While nobody was looking at it, the WebView took about 390 MB on Windows
and most of OpenDeck's idle CPU. On Linux, WebKitGTK's web and network processes
took about 270 MB together. This only works because of 7. Everything that
assumed the window exists now copes without it:

- every `get_webview_window("main").unwrap()` is now an `if let`;
- profile switches from a plugin's `switchProfile` or from the application
  watcher go to the frontend when there is a window, as before, and otherwise
  call `set_selected_profile` directly;
- `RunEvent::ExitRequested` without an exit code (the last window closing) is
  prevented. Quit and Restart pass a code and still exit.

What you lose while the window is hidden: the `showAlert`/`showOk` marks (the
frontend draws them), plugin brightness requests (they are applied through the
settings page), and every key the backend doesn't forward, such as keys with a
title or a regular icon. My plugins use none of these. They draw their own alert
image, so a refused press still shows.

One more thing broke without a window. The frontend used to send the device
brightness again when it loaded, and after akp05's shutdown command the MSD-Pro
ignores the brightness sent at registration: the images arrive, but the panel
stays dark. So `register_device` now sends it again 3 s later and redraws the
selected profile from the backend. It skips that only when the window is
*visible*: right after a resume, the window a `--hide` start destroys can
still exist 3 s later, and testing for its existence skipped the redraw on
every resume start (2026-12-03 and -04).

**Rebasing:** grep for `FORK DEVIATION 8`, and check any new
`get_webview_window("main")` call for the case where there is no window.

## 9. Only ask for the active window when it matters

**File:** `src-tauri/src/application_watcher.rs`

Upstream's application watcher asks `active-win-pos-rs` for the active window
every second. On KDE Wayland that crate uses kdotool, which loads a KWin script,
calls `run` and then `stop` on `/Scripting/Script<id>`, and unloads it again.
Once a second, for as long as OpenDeck runs. KWin numbers scripts by how many
are loaded at that moment, so ids get reused. When a new script gets an id
that's already taken, its D-Bus object silently fails to register, and kdotool's
`stop` hits another program's script and deletes it. That's how a long-lived
KWin script of one of my plugins kept disappearing.

The watcher now skips the check unless an application has a profile tied to it
(`applications.json` isn't empty) or the window is open, since the profile
manager lists the applications it has seen. With neither, which is my normal
setup, nothing touches KWin at all. Tying a profile to an application turns the
polling back on within a second, without a restart.

**Upstream:** not proposed. The real bug is in kdotool, which shouldn't address
its script by an id KWin may hand out twice, and in KWin's id reuse. Fixing
either would help everyone.

**Rebasing:** re-apply the `wanted` check at the top of the first loop in
`init_application_watcher`.
