# TheIsle Overlay

[Tiếng Việt](README.md) · **English**

Map overlay for **The Isle: Evrima** (Gateway). Circular minimap pinned to the
game window · full map with POIs, place names, waypoints and travel trails ·
dino stats + Garage (Gacha) with **3D preview** · a **skin editor** for all ten
colour zones, applied straight to the dino you are playing — all three from the
IslePilot system, one Steam login **for every server** · bilingual VI/EN
interface · one-click install with auto-update.

**Free**: proximity **voice** over IsleVOIP, and your own position updating
continuously (no more pressing Tab) — through the voice feed while in a
channel, or through passive packet capture (Npcap) with no channel needed at
all. The **paid Pro tier** adds **friend positions** on the map and realtime
stats; **Pro+** adds AI animals, edible plant zones and bleeding/fractures. See
the "Pro / Support" tab in the app.

## What is open source?

The code in this repository is released under the [MIT license](LICENSE). **The
official app on the Releases page also has closed-source parts** that are not in
this repository.

| | Open source here | Official app only |
|---|---|---|
| Full map, minimap, waypoints, trail | ✅ | |
| Dino stats, Garage, skin editor (IslePilot) | ✅ | |
| Voice, realtime position via Npcap | | Free, closed source |
| Friend positions, realtime stats | | Pro, closed source |
| AI animals, edible plant zones, bleeding/fractures | | Pro+, closed source |

The open code starts from 1.5.2, the last version before the app gained
closed-source parts, so some screens differ from today's official app. A build you
make yourself is called **TheIsle Overlay Open** and keeps its own settings folder.
Map imagery, game art and 3D models are not under the MIT license, see
[NOTICE.md](NOTICE.md). To contribute, see [CONTRIBUTING.md](CONTRIBUTING.md).

▶️ **Install & usage video guide** (Vietnamese):

[![TheIsle Overlay video guide](https://img.youtube.com/vi/R2IzwqHapuw/hqdefault.jpg)](https://y2u.be/R2IzwqHapuw)

![Minimap with a friend marker, stat bars, Prime quests and the voice strip over the running game — the dino wears a skin just changed in the app](docs/screenshot-ingame.jpg)

![Full map with place names and POI layers](docs/screenshot-fullmap.png)

![Your Dino tab with stats and Prime progress](docs/screenshot-dino.png)

![Garage (Gacha) tab: a parked dino in 3D with growth, stats and a Restore button](docs/screenshot-garage.png)

![Skin editor: ten colour zones, a 3D preview of the species you are playing, applied live](docs/screenshot-skin.png)

![Voice tab: proximity voice over IsleVOIP, device pickers and who is in earshot](docs/screenshot-voip.png)

## Features (official app)

- **Circular minimap** pinned to a corner of the game window, click-through so it
  never blocks play. North stays up, with an arrow showing your direction of travel.
- **Full map**: smooth zoom/pan, 12 toggleable layers (fresh water, water, salt licks,
  mud wallows, sanctuaries, migration zones, AI patrol zones, food zones, animals
  with per-species icons 🐗🦌🐢, region names, landmarks, and a live **server
  POI** layer from IslePilot), with place names drawn directly on the map; a
  collapsible layer list and a clear-trail button to declutter mid-session.
  Opening the map by hotkey lands on the map tab.
- **Basemaps**: the official app uses IslePilot imagery (default) or Vulnona. The
  open code here uses Vulnona (default) or the hand-drawn
  [IsleMaps](https://www.islemaps.com/) light/dark art. Switch in Settings;
  applies to both the full map and the minimap.
- **Waypoints**: right-click to drop, rename/recolor, delete, quick icons
  (💀 death spot, 🏠 nest…); the minimap gets a rim arrow with bearing +
  distance to the nearest one.
- **Search & navigation**: search places/waypoints, paste coordinates to jump
  there, follow mode with an edge arrow leading back to your position.
- **Travel trail** recorded per session, with the previous session's path restored.
- **Your dino**: growth, health, hunger, thirst, stamina, Carb/Protein/Lipid
  nutrition and Prime progress (with Vietnamese translation) from the IslePilot
  system; compact stats strip + Prime quest card under the minimap. One Steam
  login works on **every IslePilot server** — switch servers and the data follows.
- **Garage (Gacha) with 3D preview**: each parked dino is a card with an
  orbitable **3D model in its own skin colours** + growth + Park/Restore/
  Rename/Sell; models download once and open instantly (and offline) after.
- **Skin editor**: ten colour zones, a 3D preview of the species you are actually
  playing, colour sets saved **on your own machine**, applied straight to the dino
  in game (the server must have live skins enabled).
- **Voice (IsleVOIP)** *(free)*: proximity voice, private channels by name,
  push-to-talk, per-person volume — nothing else to install (if you have the
  official IsleVOIP app, quit it while using the Voice tab: same Steam account,
  so the two fight over one voice session).
- **Friend positions** *(Pro)*: pair both ways with an invite code and see each
  other on the map while on the same game server — any species, and **you no
  longer need to share a voice channel** if both sides have packet capture on
  (see below).
- **Realtime position via Npcap** *(free, needs [Npcap](https://npcap.com)
  installed separately)*: the app reads your position straight out of the game's
  own UDP traffic — passive, read-only, never touches the game process — so a
  continuously updating position (and friends seeing you) no longer needs a
  voice channel. Npcap is not bundled (separate license); Settings links to
  the installer when it is missing.
- **Realtime HP / hunger / thirst / stamina** *(Pro, same Npcap source)*: read
  straight off the wire, so they move with every bite instead of waiting for an
  IslePilot poll every 5-60 seconds.
- **Global hotkeys** rebindable in-app, bilingual UI, automatic updates.

## Install

Download `TheIsle Overlay_x.x.x_x64-setup.exe` from
[Releases](https://github.com/toantranct/theisle-overlay/releases) and run it.
On first launch the app downloads the map data (~3 MB) to your machine.

> Download the official app only from the Releases page above. Installers from
> **2.0.0** on include closed-source parts; the "Source code" archives GitHub
> attaches contain only this repository.

Requires **Windows 10/11 64-bit**. WebView2 is already present on most Windows 11
installs; the installer fetches it if missing.

> Windows may show a SmartScreen warning because the installer is not
> code-signed. Click **More info → Run anyway**.

## Connecting "Your Dino" (IsleHub, IslePilot)

The **Dino** tab reads your own dino's stats (growth, health, hunger, thirst,
stamina, nutrition, Prime progress) from the server's own system: **IsleHub** or
**IslePilot**. IslePilot servers come in **2 kinds**, so there are **2 ways to
sign in** — pick the one for the server you play:

| Server | Sign in with |
|---|---|
| Dat Viet 1, Dat Viet 2 and other IsleHub servers | **IsleHub servers box** |
| IslePilot servers | **Way 1 · Token** |
| SDVN #1, #2, #3 | **Way 2 · Per server** |

**Not sure?** Do Way 1 first; if the Dino tab still cannot see your dino in game,
add Way 2 for that server. You can use both ways and several servers at once —
the app follows whichever one sees your dino online and switches by itself when
you change servers in game.

**IsleHub servers:** Dino tab → **IsleHub servers** box → **Sign in** next to your
server → sign in with Steam in the server's window. Once per server; stats,
position, **Garage** and **Skin** update live (about every 5 s).

**Way 1 — Token sign-in (recommended):** Dino tab → **Way 1** box → **Sign in
with Steam** → sign in inside the islepilot.eu window, which closes itself. Do it
**once**; it covers every server that takes the token and adds the **Garage**,
live skin editing, the **server POI** layer and ticks your current mutations in
the **Mutations** tab. If the window fails to catch the token, open *"Or paste
the token manually"* and paste the token (or the whole `theisle-overlay://…`
link).

**Way 2 — Sign in per server (SDVN and servers without the token):** **Way 2**
box → quick-pick **SDVN #1 / #2 / #3** (or paste another server's IslePilot page
link: `https://xxx.islepilot.eu`, `https://islepilot.eu/p/server-name` or its own
domain) → **Sign in with Steam** → sign in with Steam on the server page that
opens. Once per server. The Garage and Skin still work; stamina needs Npcap +
Pro. If sign-in fails, open *"Can't sign in? Paste the cookie by hand"*:

1. Open the server page in your browser and sign in with Steam there. Press
   **F12** (or right-click → **Inspect**) and open the **Application** tab
   (Chrome) / **Storage** (Firefox).

   ![Open DevTools and the Application tab](docs/guide-dino-1-devtools.png)

2. Pick **Cookies** → the server's domain → click the **`islepilot_player`**
   cookie → copy the whole **Value**.

   ![Copy the islepilot_player cookie value](docs/guide-dino-2-copy-cookie.jpg)

3. In the app: paste it into the cookie box → **Verify & save cookie**.

   ![Enter the server link, paste the cookie and save in the app](docs/guide-dino-3-paste-app.jpg)

If the server runs a **live map**, the app detects it and enables automatic
position — no manual coordinate copying needed; when the server has the live map
disabled the option locks itself off.

## How light is it?

Measured on a real machine: **Intel Core i5-14400F (10 cores / 16 threads), 32 GB
RAM, RTX 3060 Ti, Windows 11 Pro build 26200, 100% display scaling** — release
build v1.0.0:

| Item | Size |
|---|---|
| Installer | **4.3 MB** |
| Installed executable | 17.8 MB |
| Map data downloaded on first run | 2.9 MB (2.6 MB basemap + 0.3 MB point data) |
| **Total disk footprint** | **~21 MB** |

| At runtime | RAM (working set) | Idle CPU |
|---|---|---|
| Full map **and** minimap open | **522 MB** (8 processes) | 0.18% |
| Full map hidden with `Ctrl+Alt+F` (the while-playing scenario) | **448 MB** | 0.08% |

**CPU is essentially zero** because the app has no repaint loop — it draws only
when new data arrives.

## Things to know

1. **Game display mode**: no out-of-process overlay can draw over **Exclusive
   Fullscreen** — a Windows limitation. Use **Windowed** or **Borderless
   Fullscreen**. The app reads your game config and warns you if the mode is wrong.
2. **A pasted position does not update by itself**: you press `Tab` →
   **Asset Location** in game whenever you want an update (always works, no
   sign-in). Two free ways update it continuously: the voice feed while
   in a channel, or packet capture (Npcap) with no channel needed — see the
   anti-cheat section below.
3. **Heading needs two coordinate copies** at least 20 m apart; samples older than
   10 minutes expire so the arrow never points the wrong way.
4. **Only one instance can run** — global hotkeys are system-exclusive, so two
   copies would fight over them.
5. **Low-RAM machines**: hide the full map with `Ctrl+Alt+F` while playing —
   the app trims the hidden window's memory. Clicking X parks the app in the
   **system tray** (icon next to the clock), Steam/Discord-style — left-click
   the icon to bring it back, right-click → Quit to exit fully.
6. **Hotkeys taken by another app** are reported at startup; rebind them in Settings.
7. **The "Your dino" feature** supports IslePilot-based servers — see
   [Connecting "Your Dino"](#connecting-your-dino-islepilot). The recommended
   Steam-login mode reads a stable JSON API; only the legacy server + cookie
   mode parses the server's web pages, so that path **can break whenever
   IslePilot changes their markup** — the app flags it when it detects a new
   deployment. If this part fails, the map features are **unaffected**.
8. **Ask your server admins** before using it routinely — some servers have their
   own rules about third-party tools. Auto-position only turns on when the app
   detects that the server runs a live map; it locks itself off when the live map
   is disabled, and a manual choice you make is always respected.
9. **Your login token/cookie** is encrypted with Windows DPAPI and can only be
   decrypted by your Windows account on that machine.
10. **SmartScreen** warns on first install because the installer is not code-signed
   (certificates cost a yearly fee). Later auto-updates are not prompted again.

## Anti-cheat safety

The game runs kernel-level Easy Anti-Cheat. The app is designed to **stay out of the
game process**. It is a third-party tool and is not certified by Easy Anti-Cheat or
the game's developer.

**The open-source code in this repository:**

- Position comes from the **clipboard**, when you press Tab → "Asset Location" in
  game yourself, or from the server's live map if the server has one.
- Hotkeys use `RegisterHotKey` (Windows' cooperative API), **not** a keyboard hook.
- Dino stats, Garage and 3D models come over **HTTPS from the IslePilot system**.
- It does not read game memory, inject DLLs, hook DirectX, send synthetic input or
  capture network packets.

**The official app adds** (since 2.1.0, optional, needs
[Npcap](https://npcap.com) installed separately):

- **Passive reading of the game's UDP traffic** for your own position and stats.
  Pro+ also reads AI animals and plants around you. The app does not show other
  players' positions from this traffic; friend positions appear only when both
  sides have agreed to pair.
- It does not modify, inject or spoof packets, and opens no handle into the game
  process.

CI rejects forbidden API calls (`scripts/check-forbidden-apis.ps1`). The full list
is at the top of `src-tauri/src/win/mod.rs`.

## Development

Requirements: Node 22+, Rust stable (MSVC), WebView2.

```powershell
npm install
npx tauri dev                        # run dev

# Drive the UI without the game running:
$env:THEISLE_REPLAY = "path\to\replay_sample.txt"; npx tauri dev

# Tests
npm run check                        # svelte-check
cd src-tauri; cargo test --workspace # all Rust tests
cargo clippy --workspace -- -D warnings
..\scripts\check-forbidden-apis.ps1

# After each in-game map update (run for every downloaded basemap):
cargo run --bin verify_data --features devtools -- --source vulnona
cargo run --bin verify_data --features devtools -- --source islemaps-light
cargo run --bin verify_data --features devtools -- --source islemaps-dark
cargo test -p theisle-overlay --lib -- --ignored parse_real_cache
```

A build you make yourself sends no usage data and does not update itself. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

Map data is **fetched on first run, never bundled** — it is a personal copy on
your machine, not a redistribution.

- Basemap: [VulnonaMAP](https://vulnona.com/game/map/) (Coco.N) — stitched
  from in-game captures. Imagery copyright Afterthought LLC (The Isle).
- IsleMaps basemap (optional, downloaded only when selected in Settings) and
  animal spawn points: [islemaps.com](https://www.islemaps.com/) (Pont & Emeara).
- POIs: [myislemap.com](https://myislemap.com/), VulnonaMAP, wiredredman's
  Steam guide.
- Parts of the official app's packet decoder (not in this repository) are ported from
  [IsleLiveMap](https://github.com/klong-dev/IsleLiveMap) 1.4.3 (© 2026 klong-dev,
  MIT).

Unaffiliated with Afterthought LLC.

## Contact & Support

Developed by **Trần Quốc Toản**.

- 📧 Email: toantranct1@gmail.com
- 🐛 Bugs / suggestions: [GitHub Issues](https://github.com/toantranct/theisle-overlay/issues)

In the official app the map, voice and realtime position are free. Friend positions
and realtime stats are part of the paid Pro tier, which helps cover server costs; see
the "Pro / Support" tab in the app for prices. If you find it useful, you can also buy
the author a coffee:

<img src="docs/qr_donate.png" alt="VietQR — Techcombank 8866886767 TRAN QUOC TOAN" width="280">

**Techcombank · 8866886767 · TRAN QUOC TOAN**

## License

Source code: [MIT](LICENSE) © 2026 Trần Quốc Toản. Images, map data, the name and the
logo are not covered, see [NOTICE.md](NOTICE.md).
