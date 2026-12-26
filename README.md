# NXForge

![Release](https://img.shields.io/github/v/release/alfaizusman/nxforge) ![Stars](https://img.shields.io/github/stars/alfaizusman/nxforge) ![License](https://img.shields.io/badge/license-MIT-blue)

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
- 🛠️ **Optional compatibility fixes** — PAK v10 and memory-pool checkboxes,
  with IPA packaging validation enabled in both iOS workflows
- 🎨 Optional launcher themes: background art, game logo, coloured controls
- ⚡ **Fast parallel downloads** with automatic fallback, plus an early
  check so bad secrets or links fail in the first minute
- ✂️ **Optional RomFS split** — small IPA + separate `RomFS.img`; works
  with DLC too, at your own risk
- 🚀 **Fast upload, your choice** — GoFile, DropDrive, BuzzHeavier,
  `both`, or `all`; link(s) land in your job summary, with a final
  report at the end of every run
- 🔐 **Private by design** — links and `prod.keys` live only in Secrets
- 📱 **iPhone 15 / A16 support** via Muhammad's `nxnative-nobc` fork

## How it works

1. Fork this repo and add your dump link(s) and keys as Secrets.
2. Run the **NXForge** workflow from the Actions tab.
3. It downloads your dump, prepares it, and builds an unsigned IPA
   with NXNative.
4. The IPA is uploaded to your chosen host and the link is printed in
   the job summary. Build logs are kept for 7 days.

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

## 🛠️ Optional compatibility fixes

**Actions → [NXForge Optional Fixes](https://github.com/alfaizusman/nxforge/actions/workflows/optional-fixes.yml) → Run workflow**

Use the normal **NXForge** workflow first. If you run into one of the
specific problems below, use **NXForge Optional Fixes** with the same
game secrets and build options. It's a full build, not an IPA patch;
no previous IPA download link is required.

| Fix | Default | When to use it |
| --- | --- | --- |
| **PAK v10 fix** (`pak_v10_fix`) | Off | Shader extraction fails with an unsupported Unreal Engine PAK version 10. Uses the compatible PAK reader before shader compilation. |
| **Memory-pool fix** (`memory_pool_fix`) | Off | The game crashes with `SIGABRT` in `mtl_alias_drop_pool` during memory-pressure cleanup. Prevents stale texture-cache references from being freed twice. |
| **IPA packaging fix** | Always on (both iOS workflows) | Rebuilds split IPAs with clean ZIP headers and verifies archive integrity before upload, including standard (non-split) IPA validation. |

Enable only the fix that matches your issue; both can be enabled if
needed. The memory-pool fix does **not** increase the device's RAM limit
and is not a general out-of-memory fix. It may help on 4 GB devices
where memory pressure occurs more often, but is not restricted to them.

> **Testing status:** The optional source changes and IPA packaging checks
> have been validated locally. The memory-pool patch has built successfully
> in a separate runtime test, but actual game stability still needs
> on-device validation. The main workflow includes the IPA packaging fix only;
> the two experimental compatibility fixes remain exclusive to Optional Fixes.

## Tested games

<details><summary><b>A Short Hike</b></summary>

- **Performance:** Flawless
- **Device:** iPhone 15 base
- **Notes:** Builds and runs, no issues
</details>

<details><summary><b>OMORI</b></summary>

- **Performance:** Working
- **Device:** iPhone 12 base
- **Notes:** Update v1.0.2 applied
</details>

<details><summary><b>Pokémon Legends: Arceus</b></summary>

- **Performance:** 60 FPS
- **Device:** iPhone 15 (A16)
- **Notes:** Works well
</details>

<details><summary><b>Another Crab's Treasure</b></summary>

- **Performance:** Working
- **Device:** iPhone 13 base
- **Notes:** Split RomFS
</details>

<details><summary><b>Wild West Crops</b></summary>

- **Performance:** 60 FPS
- **Device:** iPhone 15
- **Notes:** Works well
</details>

<details><summary><b>Mario Kart 8 Deluxe</b></summary>

- **Performance:** 60 FPS (30 + frame gen)
- **Device:** iPhone 13 base / A16
- **Notes:** Split RomFS + DLC, ~1 GB RAM, long shader compile, serious heat
</details>

<details><summary><b>PAYDAY 2</b></summary>

- **Performance:** Working
- **Device:** iPhone 13 base
- **Notes:** Update 1.1.0, 20 GB memory fix
</details>

<details><summary><b>God Eater 3</b></summary>

- **Performance:** 32-60 FPS
- **Device:** iPhone 13 base
- **Notes:** Update 2.5.1
</details>

<details><summary><b>Borderlands GOTY</b></summary>

- **Performance:** 60 FPS
- **Device:** iPhone 17
- **Notes:** Works well
</details>

<details><summary><b>Sonic Frontiers</b></summary>

- **Performance:** 30 FPS
- **Device:** iPhone 13 Pro Max
- **Notes:** Custom buttons
</details>

<details><summary><b>FATAL FRAME: Mask of the Lunar Eclipse</b></summary>

- **Performance:** 30 FPS locked
- **Device:** iPhone 17 base
- **Notes:** Works well
</details>

<details><summary><b>Outer Wilds</b></summary>

- **Performance:** 60 FPS smooth
- **Device:** iPhone 17 base
- **Notes:** Works well
</details>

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
