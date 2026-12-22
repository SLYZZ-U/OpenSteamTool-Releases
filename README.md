# OpenSteamTool

Ready-to-use Windows binaries. Source code is not published here.

## Files

| File | Purpose |
|---|---|
| `OpenSteamTool-Setup.exe` | Installer (recommended). Finds Steam, copies the DLLs and the game files. |
| `OpenSteamTool.dll` | Main DLL (copy it to the Steam folder for a manual install). |
| `dwmapi.dll` | Support DLL, goes with `OpenSteamTool.dll`. |
| `xinput1_4.dll` | Support DLL, goes with `OpenSteamTool.dll`. |

## Requirements

- Windows 10 or Windows 11, 64-bit.
- Steam installed (default `C:\Program Files (x86)\Steam`).
- Administrator rights for the installer (it writes into the Steam folder).

## Install

1. Close Steam.
2. Run `OpenSteamTool-Setup.exe` and click Install.
3. Start Steam again.

Manual install: copy the three DLLs (`OpenSteamTool.dll`, `dwmapi.dll`, `xinput1_4.dll`) into the Steam install folder (the one with `steam.exe`).

## Update

Run the installer again. Your personal files (`opensteamtool.toml`, Lua files, size cache) are kept.

## Uninstall

1. Close Steam.
2. Delete `OpenSteamTool.dll`, `dwmapi.dll` and `xinput1_4.dll` from the Steam install folder.
3. Optionally delete the `opensteamtool` folder in the Steam directory (logs, Lua config, size cache).
4. Start Steam again. Steam works normally without these files.

## Downloads and checksums (v1.0.2)

From the [Releases page](https://github.com/SLYZZ-U/OpenSteamTool-Releases/releases/tag/v1.0.2):

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `OpenSteamTool-Setup.exe` | 1866240 | `71d1cb5dd8ef2a91f5f982de7022d544bd353e0a4681eca9c269e0666533c04f` |
| `OpenSteamTool.dll` | 2181632 | `e28892a1eef82db0f4f7f9c89a3c92ef2d25e86e4ce2b4fd6015958296272fb1` |
| `dwmapi.dll` | 141824 | `3bad880296c82467929f8826c6dbade32dcf48b773691ea1311c45dc16c43c4f` |
| `xinput1_4.dll` | 125952 | `40977c0570f52fb9e8f001dccac7829384ab43300070a222ea989d22c72d0900` |

Check a file in PowerShell: `Get-FileHash .\OpenSteamTool.dll -Algorithm SHA256`.

## Screenshots

Screenshots are stored in the source repository under `docs/screenshots/` and are not mirrored here yet.

## FAQ

**Steam does not start after install.**
Close Steam, delete the three copied DLLs from the Steam folder, start Steam again. Then report the problem.

**A game shows a wrong size.**
v1.0.1 adds the real base game size: the Hub computes it (`GET /api/real-size?app=<id>`, cache `opensteamtool/real_sizes.tsv`) and the DLL uses it when the Lua only pins a subset of depots. Call of Duty: Modern Warfare III (3595270) shows 62.5 GiB. You can also ask for a size refresh from the Hub.

**Is my configuration overwritten on update?**
No. `opensteamtool.toml`, your Lua files and the size cache are kept.

**Does it work without internet?**
The DLL loads, but exact sizes and manifests need network access.

**Windows Defender or SmartScreen shows a warning.**
The binaries are not code-signed. Compare the SHA-256 hashes above before running.

## Notes

- Game sizes shown in Steam come from the real manifests when available.
- If something breaks, delete the copied DLLs and run the installer again.
- See [SECURITY.md](SECURITY.md) for vulnerability reports.
