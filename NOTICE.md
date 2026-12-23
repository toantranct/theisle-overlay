# What the MIT license covers

The [MIT license](LICENSE) covers the **source code and documentation text** in
this repository.

It does **not** cover:

| Item | Where | Whose |
|---|---|---|
| The Isle artwork, names and in-game captures | `docs/screenshot-*`, map imagery | Afterthought LLC |
| Basemap images and map data (downloaded at run time, not stored here) | `src-tauri/src/fetch.rs` fetches them | VulnonaMAP, islemaps.com, myislemap.com |
| Dinosaur 3D models and textures (downloaded at run time, not stored here) | URLs in `src/lib/dino3d/registry.json` | IslePilot / Afterthought LLC |
| Pictures bundled with the app | `src/assets/*.jpg`, `src/assets/*.png`, `docs/*.jpg`, `docs/*.png` | Their respective owners |
| The "TheIsle Overlay" name, app icon and donation QR code | `src-tauri/icons/`, `*qr_donate.png` | Trần Quốc Toản |

If you publish your own build, use your own name, icon and donation details, and
ask the owners of the map data and models before redistributing them.

## Installers on the Releases page

Installers from 2.0.0 on are the **official app**. It has closed-source parts
that are not in this repository, and those installers are not under the MIT
license. GitHub's automatic "Source code" archives on those releases contain
this repository, not the full source of the installer.

This project is not affiliated with Afterthought LLC or IslePilot.
