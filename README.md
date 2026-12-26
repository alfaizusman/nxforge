# NXForge

> *An unofficial community GitHub Actions wrapper around
> [nxnative-nobc](https://github.com/mianmuhammadse/nxnative-nobc) by
> Muhammad, a fork of [seedds/nxnative](https://github.com/seedds/nxnative).
> All the porting magic is theirs; this repo just lets you build without
> a Mac.*

Build an unsigned iOS IPA from your own Nintendo Switch game dump using
[NXNative](https://github.com/mianmuhammadse/nxnative-nobc) and GitHub
Actions — no Mac required. It works generically: it is not tied to any
one game.

> **No game files are included in, or distributed by, this repository.**
> You must supply a dump of a game you own, dumped from your own console,
> along with your own keys. Requests for game files, download links, or
> keys will be closed.

## Features

- ☁️ **No Mac needed** — the whole build runs on GitHub Actions
- 🎮 **Base + update + DLC** — multiple DLC files at once, one link per line
- 🔗 **Any download link** — Google Drive or any direct link
- 📦 **Archive extraction built in** — `.zip`, `.7z`, `.rar` (even nested);
  plain `.nsp` / `.nsz` work too
- 🗜️ **NSZ decompression** handled for you
- 🎨 Optional launcher themes: background art, game logo, coloured controls
- ⚡ **Fast parallel downloads** with automatic fallback, plus an early
  check so bad secrets or links fail in the first minute
- ✂️ **Optional RomFS split** — small IPA + separate `RomFS.img`; works
  with DLC too, at your own risk
- 🧹 **Disk cleanup for large games** during the build
- 🚀 **Fast upload, your choice** — GoFile, DropDrive, BuzzHeavier,
  `both`, or `all`; link(s) land in your job summary, with a final
  report at the end of every run
- 🔐 **Private by design** — links and `prod.keys` live only in Secrets
- 📱 **iPhone 15 / A16 support** via Muhammad's `nxnative-nobc` fork
- 🧾 **Build logs kept** as a small artifact for debugging

## How it works

1. Fork this repo and add your dump link(s) and keys as Secrets.
2. Run the **NXForge** workflow from the Actions tab.
3. It downloads your dump, prepares it, and builds an unsigned IPA
   with NXNative.
4. The IPA is uploaded to your chosen host and the link is printed in
   the job summary. Build logs are kept for 7 days.

## Requirements

- A GitHub account
- A dump of a game you own (`.nsp` / `.nsz`), plus an update if you want one
- Your own `prod.keys`, dumped from your own console
- A private download link for the file(s) — Drive or direct, plain or archived

## Setup

Add these secrets in **Settings → Secrets and variables → Actions**:

| Secret | What |
| --- | --- |
| `BASE_URL` | Base game link. Multipart: space-separated part links |
| `PROD_KEYS` | Full contents of your `prod.keys` |
| `UPDATE_URL` | Optional. Update link. Multipart same as base |
| `DLC_URL` | Optional. DLC link(s), one per line |
| `GOFILE_TOKEN` | Optional. Without it, guest upload |
| `DROPDRIVE_TOKEN` | Optional. Without it, anonymous upload |
| `BUZZHEAVIER_ACCOUNT_ID` | Only for `buzzheavier` / `all`. Keep secret |
| `BUZZHEAVIER_FOLDER_ID` | Only for `buzzheavier` / `all` |

Secrets are never copied when a repo is forked. Never commit your dump,
keys, or links.

## Running a build

**Actions → NXForge → Run workflow**:

| Input | What |
| --- | --- |
| `game_name` | Short name, letters/numbers/dashes |
| `base_format` | `nsz` or `nsp`, must match your file |
| `split_romfs` | `true` = smaller IPA + separate RomFS (with DLC: at your own risk) |
| `theme_color` | Optional hex colour, e.g. `D97706` (empty = no theme) |
| `background_url` | Optional background image URL |
| `logo_url` | Optional transparent logo PNG URL |
| `theme_style` | Play button style: pill, angled, plaque, brush, outline |
| `upload_host` | `gofile`, `dropdrive`, `both`, `buzzheavier`, or `all` |

Update and DLC are included automatically if their secrets are set.
When it finishes, download the IPA from the link in the job summary and
sideload it yourself. If you split RomFS, put `RomFS.img` in the app's
Documents folder (exact name: `RomFS.img`).

## Tested games

| Game | Status |
| --- | --- |
| A Short Hike | ✅ Builds and runs flawlessly |
| OMORI | ✅ Builds and runs; update applied (v1.0.2) |
| Pokémon Legends: Arceus | ✅ 60 FPS on A16 (iPhone 15) |
| Another Crab's Treasure | ✅ Builds and runs with split RomFS |
| Wild West Crops | ✅ 60 FPS on iPhone 15 |
| Mario Kart 8 Deluxe | ✅ Split RomFS + DLC, steady 60 FPS on screen (30 + frame gen), ~1 GB RAM on A16; long first shader compile, serious heat; also 60 FPS on iPhone 13 base |
| PAYDAY 2 | ✅ working (update 1.1.0). Fixed by increasing the memory region from 16 GB to 20 GB in the IPA (no env.txt needed) |
| God Eater 3 | ✅ working, 32-60 FPS on iPhone 13 base (update 2.5.1) |
| Borderlands GOTY | ✅ working, 60 FPS on iPhone 17 |
| Sonic Frontiers | ✅ 30 FPS on iPhone 13 Pro Max, custom buttons |
| FATAL FRAME: Mask of the Lunar Eclipse | ✅ 30 FPS locked on iPhone 17 base |
| Outer Wilds | ✅ 60 FPS smooth |

The fork also adds A16 support tested with **Metroid Dread**,
**Breath of the Wild** (needs the Increased Memory Limit capability when
signing), and **Until Then**. For hundreds more games, see
[NXNative's tested list](https://github.com/mianmuhammadse/nxnative-nobc/blob/no-bc/dm/games/README.md#games)
and the [Community Game Compatibility List](https://heyflorin.github.io/nx-game-list/).
Compatibility depends on NXNative and your device.

## ⚠️ Security notes

- **Keep your builds private.** Anyone with the upload link can download
  your IPA, and public logs/summaries are visible to others.
- **Never share your `prod.keys`**, links, or secrets — not in issues,
  not in pull requests.
- **Don't run untrusted forks or branches with your secrets.**

## Troubleshooting

- **Early check failed** — fix the secret or link it names, run again.
- **Download fails** — the link must download without interactive sign-in.
- **Decryption fails** — `PROD_KEYS` must be complete and unmodified.
- **Build fails partway** — check the build-logs artifact; it may be an
  NXNative compatibility issue with that game.

## Credits

- [NXNative](https://github.com/mianmuhammadse/nxnative-nobc) by
  mianmuhammadse — the actual porting/build tooling. This repo is only
  a GitHub Actions wrapper around it.
- [`nsz`](https://github.com/nicoboss/nsz) and
  [`gdown`](https://github.com/wkentaro/gdown), used during the build.

## License and disclaimer

Forks and improvements are welcome — a credit link back to NXForge is
appreciated. 💕

MIT for this repo's own contents only; it grants no rights to NXNative,
Nintendo material, or any game. Unofficial project, not affiliated with
Nintendo, Apple, or NXNative's authors. Use only with games and keys you
legally dumped from hardware and media you own.
