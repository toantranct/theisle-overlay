# Contributing

Bug reports, fixes, map corrections and translations are welcome, in Vietnamese
or English. *Bạn có thể viết issue và pull request bằng tiếng Việt.*

## Setup

You need Windows 10/11, Node 22+, Rust stable (MSVC) and WebView2.

```powershell
npm ci
npx tauri dev
```

Your build is called **TheIsle Overlay Open**. It keeps its own settings
(`%APPDATA%\TheIsleOverlayOpen`), sends no usage data (that needs a key only
official builds have) and does not update itself.

Quit the official app first if you have it: both use the same global hotkeys and
the same `theisle-overlay://` login link. Start the official app again afterwards
and it takes the link back.

## Before you open a pull request

```powershell
npm run check
npm run build
.\scripts\check-forbidden-apis.ps1
.\scripts\check-versions.ps1
cd src-tauri
cargo test --workspace
cargo clippy --workspace -- -D warnings
```

CI runs the same checks. Add a test when you fix a bug in `overlay-core`.

## Rules that are not up for debate

The game runs Easy Anti-Cheat. Code in this repository must never open the game
process, read or write its memory, inject a DLL, hook DirectX, install a keyboard
hook, send synthetic input or capture network packets. The full list is at the
top of `src-tauri/src/win/mod.rs`.

## Where things are

| Path | What |
|---|---|
| `src-tauri/crates/overlay-core` | Coordinates, calibration, clipboard parsing, trail. Pure logic, no OS calls |
| `src-tauri/src/win` | Overlay window and game window tracking |
| `src-tauri/src/islepilot` | Dino stats, Garage and skins from IslePilot |
| `src/main`, `src/minimap` | Svelte interface |
| `worker` | Usage statistics and feedback backend (Cloudflare Workers) |

By sending a contribution you agree that it is released under the MIT license.
