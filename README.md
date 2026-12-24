<div align="center">

<img src="docs/screenshots/promo-cover.png" width="640" alt="OpenSteamTool">

# OpenSteamTool

**Steam, unlocked.** A clean Windows tool for Steam: Lua library, real game sizes, cloud saves and a native Hub.

[![Download](https://img.shields.io/badge/Download-v1.0.4-2563eb?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/SLYZZ-U/OpenSteamTool-Releases/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078d4?logo=windows&logoColor=white)](#requirements)
[![Closed source](https://img.shields.io/badge/Source-Closed-6b7280)](#)

[![Watch the promo video](docs/screenshots/promo-cover.png)](https://github.com/SLYZZ-U/OpenSteamTool-Releases/releases/download/v1.0.4/OpenSteamTool-Promo.mp4)

▶ **[Watch the 32-second promo](https://github.com/SLYZZ-U/OpenSteamTool-Releases/releases/download/v1.0.4/OpenSteamTool-Promo.mp4)**

</div>

---

## Features

- **Unlock games and DLC** — add any AppID with `addappid`, all DLC included.
- **Multi-source Lua resolver** — ManiLuaHub, SteamTools, SteamLua, SteamToolsApp, Direct API and the bsinwhg archive, with automatic fallback.
- **Live Lua preview** — read the full Lua file in the Hub, with scroll arrows and mouse wheel.
- **Real game sizes** — base sizes computed from the real manifests only, never from appinfo estimates (e.g. MWIII: 62.5 GiB instead of 12.7 GiB, HITMAN: 76.83 GB instead of 84 MB).
- **Cloud saves** — built-in Steam Cloud sync for Lua games. Saves live in `<Steam>/OpenSteamToolCloud`, no OneDrive, no limits. Old versions are kept in `_backup`.
- **Manifest providers** — `manifestdex` (default), `wudrm`, `steamrun`, `opensteamtool`, with automatic failover.
- **Hot reload** — add, edit or delete a `.lua` file and it reloads instantly.
- **Tickets** — `setAppTicket` / `setETicket` for Denuvo, forged ticket fallback for SteamStub.
- **Stats and achievements** — `setStat`, stats API, or preset SteamID.
- **Workshop** — depot keys and manifest codes for unlocked games.
- **Family Sharing and Remote Play** — works when every member runs OpenSteamTool.
- **Online Fix** — `-onlinefix` launch option for 480-based lobby games.
- **Optional injection** — `[inject]` in config for x64/x86 game libraries.

## Screenshots

| Library | Game page |
|---|---|
| ![Library](docs/screenshots/hub-library.png) | ![Game page](docs/screenshots/hub-game-page.png) |

![Dashboard](docs/screenshots/hub-dashboard.png)

## Requirements

- Windows 10 or Windows 11, 64-bit.
- Steam installed (default `C:\Program Files (x86)\Steam`).
- Administrator rights for the installer (it writes into the Steam folder).

## Install

### Installer (recommended)

Download **[OpenSteamTool-Setup.exe](https://github.com/SLYZZ-U/OpenSteamTool-Releases/releases/latest)** and run it. It asks for administrator rights (UAC), finds your Steam folder, asks you to close Steam, then installs:

- `OpenSteamTool.dll`, `dwmapi.dll`, `xinput1_4.dll` in the Steam root
- `OpenSteamToolHub.exe` (optional)
- `opensteamtool.toml` from the example (existing config is kept)
- `opensteamtool/pattern/...` and `opensteamtool/ipc/...` offset caches

Silent mode: `OpenSteamTool-Setup.exe /S [/NOHUB] /DIR="C:\Program Files (x86)\Steam"` (Steam must be closed).

### Manual

1. Close Steam.
2. Copy `OpenSteamTool.dll`, `dwmapi.dll` and `xinput1_4.dll` to the Steam root folder (next to `steam.exe`).
3. Start Steam. Put your Lua files in `<Steam>/config/lua`, or open the Hub and install a game.

## Hub

Open `OpenSteamToolHub.exe` from the Steam folder. The Hub is a native Windows app (Direct2D) with:

- **Dashboard** — Steam status, Lua count, sources, quick actions.
- **Library** — installed Lua files, game pages, uninstall, open folder.
- **Install a game** — search by name or AppID, pick a source, preview the Lua, test and install.
- **Sources & archives** — source health, archive cache, real-size data.
- **Lua folder / Refresh / Archive cache** — tools in the sidebar.

The Hub also serves a local web UI on `http://127.0.0.1:27311`.

## Lua example

```lua
addappid(1361510)                                  -- unlock game
addappid(1361511, 0, "<64-hex depot key>")         -- depot with key
addtoken(1361510, "2764735786934684318")           -- access token
setManifestid(1361511, "5656605350306673283")      -- pin manifest
setAppTicket(1361510, "0100000000000000...")       -- Denuvo app ticket
setETicket(1361510, "0100000000000000...")         -- Denuvo eticket
setStat(1361510, "76561198028121353")              -- achievement SteamID
addworkshop(1361510, "<64-hex workshop key>")      -- workshop depot
```

Function names are case-insensitive. Manifest codes can also come from Lua via `fetch_manifest_code(gid)` or `fetch_manifest_code_ex(app_id, depot_id, gid)`, with the `http_get` / `http_post` helpers.

## Configuration

Copy `opensteamtool.example.toml` to `<Steam>/opensteamtool.toml` (next to `steam.exe`). Without it, defaults are used. The file is hot-reloaded.

```toml
[manifest]
url = "manifestdex"      # manifestdex | wudrm | steamrun | opensteamtool
failover = true

[stats]
enable_api = true

[lua]
paths = []               # extra Lua folders

[inject]
enabled = false
# library_x64 = "OpenSteamTool.GameHook.x64.dll"
# library_x86 = "OpenSteamTool.GameHook.x86.dll"

[cloud]
enabled = true
# sync_dir = "D:/OpenSteamToolCloud"

[remote]
# url_template = "https://your.server/{channel}/{component}/{sha256}.toml"
```

## Steam compatibility

Steam updates are supported automatically. On each launch the tool checks the installed Steam DLLs, downloads the matching offset pack when needed and falls back to its local cache. No manual action is required after a Steam update in most cases.

## Downloads and checksums (v1.0.4)

From the [Releases page](https://github.com/SLYZZ-U/OpenSteamTool-Releases/releases/tag/v1.0.4):

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `OpenSteamTool-Setup.exe` | 1943552 | `06413123bd1eee79dc0ac6403caac8d1105aac0a6af2fde49a144286c7805769` |
| `OpenSteamTool.dll` | 2207744 | `40dbf81edf2df50f1c971b1d389da37dba4b3be022dc795837a95e8d0b0ac617` |
| `OpenSteamToolHub.exe` | 1487872 | `9053cb4146edccc785338e6e8a82066d7d10a2107bb67ac5e176d9dfa8d0ad2a` |
| `dwmapi.dll` | 141824 | `3bad880296c82467929f8826c6dbade32dcf48b773691ea1311c45dc16c43c4f` |
| `xinput1_4.dll` | 125952 | `40977c0570f52fb9e8f001dccac7829384ab43300070a222ea989d22c72d0900` |
| `OpenSteamTool-Promo.mp4` | 17069360 | `dc74ca13219e462954146f330f9533d17846a04fff4711f9af2961c0ddf8c99e` |

Check a file in PowerShell: `Get-FileHash .\OpenSteamTool.dll -Algorithm SHA256`.

## Update

Run the installer again. Your personal files (`opensteamtool.toml`, Lua files, size cache, cloud saves) are kept.

## Uninstall

1. Close Steam.
2. Delete `OpenSteamToolHub.exe`, `OpenSteamTool.dll`, `dwmapi.dll` and `xinput1_4.dll` from the Steam install folder.
3. Optionally delete the `opensteamtool` folder and `OpenSteamToolCloud` in the Steam directory (config, cache, saves).
4. Start Steam again. Steam works normally without these files.

## FAQ

**Steam does not start after install.**
Close Steam, delete the three copied DLLs (`OpenSteamTool.dll`, `dwmapi.dll`, `xinput1_4.dll`) from the Steam folder, start Steam again. Then report the problem.

**A game shows a wrong size.**
Sizes come only from the real manifests (uncompressed chunks), never from appinfo estimates. Call of Duty: Modern Warfare III (3595270) shows 62.5 GiB and HITMAN World of Assassination (1659040) shows 76.83 GB. The Hub can refresh the real base size (cache `opensteamtool/real_sizes_exact.tsv`).

**Is my configuration overwritten on update?**
No. `opensteamtool.toml`, your Lua files and the size cache are kept.

**Does it work without internet?**
The DLL loads, but exact sizes, manifests and source checks need network access.

**Windows Defender or SmartScreen shows a warning.**
The binaries are not code-signed. Compare the SHA-256 hashes above before running.

## Notes

- Game sizes shown in Steam come from the real manifests when available.
- If something breaks, delete the copied DLLs and run the installer again.
- This software is distributed as ready-to-use binaries only; the source code is not published.
- See [SECURITY.md](SECURITY.md) for vulnerability reports.

## Know Bugs

- Some game may show wrong size 
<img width="458" height="252" alt="image" src="https://github.com/user-attachments/assets/2b347025-9c2e-4ea1-b899-2306a8b00caf" />

