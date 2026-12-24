# NXForge

> *An unofficial community GitHub Actions wrapper around
> [nxnative-nobc](https://github.com/mianmuhammadse/nxnative-nobc) by
> Muhammad, a fork of [seedds/nxnative](https://github.com/seedds/nxnative).
> All the porting magic is theirs; this repo just lets you build without
> a Mac.*

Build an unsigned iOS IPA from your own Nintendo Switch game dump using
[NXNative](https://github.com/mianmuhammadse/nxnative-nobc) and GitHub Actions —
no Mac required.

This repository contains a single GitHub Actions workflow that downloads a
game dump you supply, builds it with NXNative, and uploads the resulting
unsigned IPA to GoFile for a fast download. It works generically: it is
not tied to any one game.

> **No game files are included in, or distributed by, this repository.**
> You must supply a dump of a game you own, dumped from your own console,
> along with your own keys. Requests for game files, download links, or keys
> will be closed.

## Features

NXForge is my own builder layer on top of NXNative — the porting engine is
theirs, everything around it is built here:

- ☁️ **No Mac needed** — the whole build runs on GitHub Actions
- 🎮 **Base + update + DLC** — all three supported, with multiple DLC
  files at once (one link per line)
- 🔗 **Any download link** — Google Drive links or any direct download
  link, your choice
- 📦 **Archive extraction built in** — `.zip`, `.7z`, and `.rar` files
  (even nested archives) are extracted automatically; plain `.nsp`/`.nsz`
  files work too; RAR extraction has a fallback if the first extractor fails
- 🗜️ **NSZ decompression** handled for you before the build
- ✂️ **Optional RomFS split** (`split_romfs`) — small IPA + separate `RomFS.img`; split RomFS now works with DLC too — at your own risk, it may not work with every game
- 🧹 **Disk cleanup for large games** — frees up runner disk space during
  the build so big dumps don't run out of room
- 🚀 **Fast upload, your choice** — GoFile, DropDrive, or both (`upload_host`);
  download link(s) land in your job summary instead of the slow GitHub
  artifact download; DropDrive RomFS upload fixed
- 🔐 **Private by design** — your dump links and `prod.keys` live only in
  GitHub Secrets, never in the repo
- 📱 **iPhone 15 / A16 support** via Muhammad's `nxnative-nobc` fork
- 🧾 **Build logs kept** as a small artifact for debugging, without
  slowing down your IPA download
- ✅ **Tested by me** — A Short Hike, OMORI (with update), and Pokémon Legends: Arceus (60 FPS on A16) build and run

## How it works

1. You fork this repository and add your own dump download link(s) and keys
   as GitHub Secrets (see [Setup](#setup)).
2. You run the **NXForge** workflow manually from
   the Actions tab.
3. The workflow clones NXNative, downloads your dump, decompresses/decrypts
   it if needed, and runs NXNative's `build_ipa.sh` to produce an unsigned
   IPA.
4. The IPA is uploaded to GoFile and the download link is printed in the
   job summary. Build logs are kept as a small workflow artifact for
   7 days.

## Requirements

- A GitHub account (the workflow runs on a macOS runner with the
  `xcode-27` label; if that label is unavailable to your fork, you may need
  to adjust `runs-on` in `.github/workflows/build.yml`)
- A dump of a game you own, in `.nsp` or `.nsz` format, plus an update
  `.nsp` if you want to apply one
- Your own `prod.keys`, dumped from your own console
- Somewhere to host the dump file(s) behind a private download link.
  Google Drive links and any direct download link both work, and the
  file may be a plain `.nsp`/`.nsz` or a `.zip`, `.7z`, or `.rar` archive
  containing it — archives are extracted automatically

## Setup

Fork this repository, then go to **Settings → Secrets and variables →
Actions** in your fork and add these repository secrets:

| Secret       | What it contains                                                        |
| ------------ | ----------------------------------------------------------------------- |
| `BASE_URL`   | Private download link for your base game file (`.nsp`/`.nsz`, or an archive containing it) |
| `UPDATE_URL` | Optional. Private download link for the update (`.nsp`/`.nsz`, or an archive containing it) |
| `DLC_URL` | Optional. Private download link(s) for DLC — one per line if you have several |
| `GOFILE_TOKEN` | Optional. Your GoFile account token; without it, uploads use a guest account |
| `DROPDRIVE_TOKEN` | Optional. Your DropDrive account token; without it, uploads are anonymous |
| `PROD_KEYS`  | The full contents of your own `prod.keys` file                          |

Secrets are never copied when a repository is forked, so every fork uses
only its owner's dump and keys. Never commit your dump, keys, or download
links to the repository — the included `.gitignore` helps, but it is not a
substitute for care.

## Running a build

Go to **Actions → NXForge → Run workflow** and
fill in:

| Input         | Description                                                                 |
| ------------- | --------------------------------------------------------------------------- |
| `game_name`   | Name for the app and artifact (letters, numbers, spaces, and hyphens only)   |
| `base_format` | Format of the file behind `BASE_URL`: `nsz` (default) or `nsp`              |
| `upload_host` | Where to upload the IPA: `gofile` (default), `dropdrive`, or `both` |
| `split_romfs` | Split RomFS out of the IPA (now works with DLC too, at your own risk) |
If the `UPDATE_URL` and/or `DLC_URL` secrets are set, those files are
downloaded and included automatically; leave them unset for a base-only
build. Each link may be a Google Drive link or any direct download link,
and each file may be wrapped in a `.zip`, `.7z`, or `.rar` archive.

When the run finishes, open the job summary on the run page and download
`<game_name>.ipa` from the GoFile link there — much faster than a GitHub
artifact. Build logs are still saved as a small
`<game_name>-build-logs` artifact for debugging, deleted after 7 days.

The IPA is unsigned, so you will need to sign and install it yourself with
your preferred sideloading method.

## Tested games

### Tested with this workflow

| Game         | Status                              |
| ------------ | ----------------------------------- |
| A Short Hike | ✅ Builds and runs flawlessly       |
| OMORI        | ✅ Builds and runs; update applied (v1.0.2) |
| Pokémon Legends: Arceus | ✅ Builds and runs at 60 FPS on A16 (iPhone 15) |
| Another Crab's Treasure | ✅ Builds and runs with split RomFS |
| Wild West Crops | ✅ Builds and runs at 60 FPS on iPhone 15 |
| Mario Kart 8 Deluxe | ✅ Builds and runs, split RomFS + DLC, steady 60 FPS on screen (30 + frame gen), ~1 GB RAM (1.2 GB peak) on A16; long first shader compile, heat serious; also tested at 60 FPS on iPhone 13 (base) |
| PAYDAY 2 | ✅ working (update 1.1.0). Fixed by increasing the memory region from 16 GB to 20 GB in the IPA (no env.txt needed) |
| God Eater 3 | ✅ working, 32-60 FPS on iPhone 13 base (update 2.5.1) |
| Borderlands GOTY | ✅ working, 60 FPS on iPhone 17 |

### Tested upstream and in the fork

This workflow builds with
[mianmuhammadse/nxnative-nobc](https://github.com/mianmuhammadse/nxnative-nobc)
(branch `no-bc`), a fork of
[seedds/nxnative](https://github.com/seedds/nxnative), so its compatibility
is NXNative's compatibility. The fork adds support for the iPhone 15 and
other A16 devices without BC texture support, tested on an iPhone 15 with:

- **Metroid Dread**
- **The Legend of Zelda: Breath of the Wild** (needs the Increased Memory
  Limit capability added when signing)
- **Until Then** (Vulkan/Godot)

Not every upstream game has been run on the A16 yet, so check each game's
notes for what was actually tested and on which device.

Upstream NXNative maintains profiles and per-game notes for hundreds of
Switch games — including Tears of the Kingdom, Breath of the Wild, Super
Mario Odyssey, Mario Kart 8 Deluxe, Metroid Dread, Hollow Knight:
Silksong, Hades, Celeste, and Balatro. For the full, current picture, see:

- [NXNative's tested games table](https://github.com/mianmuhammadse/nxnative-nobc/blob/no-bc/dm/games/README.md#games)
  — every profiled game, with tested builds, engines, and known issues
- [Community Game Compatibility List](https://heyflorin.github.io/nx-game-list/)
  — filter games by platform and status

Compatibility depends on NXNative itself and on your device; a game being
listed upstream does not guarantee it runs well on every iPhone. If you
test another game with this workflow, feel free to open a pull request
adding it to the table above with its status and any limitations — without
any game files, of course.

## ⚠️ Security notes

- **Keep your builds private.** The GoFile link is printed in the job
  summary, and anyone with that link can download the IPA built from your
  game dump. In a public repository, workflow logs and summaries may be
  visible to others. Run your own builds in a private fork and never share
  the GoFile link publicly.
- **Never share your `prod.keys`**, dump download links, or secrets with
  anyone, and never paste them into issues or pull requests.
- **Don't run untrusted forks or branches with your secrets.** The workflow
  executes code from the upstream NXNative repository; only run versions
  you have reviewed.
- Treat build logs as public in a public repo. The workflow prints file
  sizes and key names/count for verification, but you should still review
  logs before sharing them.

## Troubleshooting

- **Workflow fails at startup ("No jobs were run")** — the workflow file
  itself was rejected. Check the YAML for tabs, invalid `runs-on` labels,
  or `needs:` entries pointing at jobs that don't exist.
- **Download step fails** — make sure each link can download without
  interactive sign-in. Google Drive links and direct links both work;
  archives (`.zip`/`.7z`/`.rar`) are extracted automatically.
- **Decryption/decompression fails** — your `PROD_KEYS` secret must contain
  the complete, unmodified contents of your `prod.keys`.
- **Build fails partway** — download the build-logs artifact and check the logs;
  the failure may be an NXNative compatibility issue with that game.

## Credits

- [NXNative](https://github.com/mianmuhammadse/nxnative-nobc) by
  mianmuhammadse — the actual porting/build tooling this workflow runs.
  This repository is only a GitHub Actions wrapper around it.
- [`nsz`](https://github.com/nicoboss/nsz) and
  [`gdown`](https://github.com/wkentaro/gdown), used during the build.

## License and disclaimer

Forks and improvements are welcome — a credit link back to NXForge is appreciated. 💕

The workflow and documentation in this repository are available under the
[MIT License](LICENSE). That license covers only this repository's own
contents — it does not grant any rights to NXNative, Nintendo material, or
any game.

This is an unofficial, personal project. It is not affiliated with or
endorsed by Nintendo, Apple, NXNative's authors, or the creators or
publishers of any game. Use it only with games and keys you have legally
dumped from hardware and media you own, and respect the laws that apply
where you live.
