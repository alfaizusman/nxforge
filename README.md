# NXNative iOS IPA Builder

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
unsigned IPA as a workflow artifact. It works generically: it is not tied to
any one game.

> **No game files are included in, or distributed by, this repository.**
> You must supply a dump of a game you own, dumped from your own console,
> along with your own keys. Requests for game files, download links, or keys
> will be closed.

## How it works

1. You fork this repository and add your own dump download link(s) and keys
   as GitHub Secrets (see [Setup](#setup)).
2. You run the **NXNative iOS Port (generic)** workflow manually from
   the Actions tab.
3. The workflow clones NXNative, downloads your dump, decompresses/decrypts
   it if needed, and runs NXNative's `build_ipa.sh` to produce an unsigned
   IPA.
4. The IPA, build log, and timing profile are uploaded as a workflow
   artifact, kept for 7 days.

## Requirements

- A GitHub account (the workflow runs on a macOS runner with the
  `xcode-27` label; if that label is unavailable to your fork, you may need
  to adjust `runs-on` in `.github/workflows/build.yml`)
- A dump of a game you own, in `.nsp` or `.nsz` format, plus an update
  `.nsp` if you want to apply one
- Your own `prod.keys`, dumped from your own console
- Somewhere to host the dump file(s) behind a private download link that
  [`gdown`](https://github.com/wkentaro/gdown) can fetch (for example, a
  Google Drive link)

## Setup

Fork this repository, then go to **Settings → Secrets and variables →
Actions** in your fork and add these repository secrets:

| Secret       | What it contains                                                        |
| ------------ | ----------------------------------------------------------------------- |
| `BASE_URL`   | Private download link for your base game file (`.nsp` or `.nsz`)        |
| `UPDATE_URL` | Private download link for the update `.nsp` (only if you use one)       |
| `PROD_KEYS`  | The full contents of your own `prod.keys` file                          |

Secrets are never copied when a repository is forked, so every fork uses
only its owner's dump and keys. Never commit your dump, keys, or download
links to the repository — the included `.gitignore` helps, but it is not a
substitute for care.

## Running a build

Go to **Actions → NXNative iOS Port (generic) → Run workflow** and
fill in:

| Input         | Description                                                                 |
| ------------- | --------------------------------------------------------------------------- |
| `game_name`   | Name for the app and artifact (letters, numbers, spaces, and hyphens only)   |
| `base_format` | Format of the file behind `BASE_URL`: `nsz` (default) or `nsp`              |
| `has_update`  | Set to `true` to also download and apply the update from `UPDATE_URL`       |

When the run finishes, download the `<game_name>-unsigned-ipa` artifact from the
run page. It contains the unsigned `<game_name>.ipa`, plus `build.log` and
`profile.tsv` for debugging. Artifacts are deleted after 7 days.

The IPA is unsigned, so you will need to sign and install it yourself with
your preferred sideloading method.

## Tested games

### Tested with this workflow

| Game         | Status                              |
| ------------ | ----------------------------------- |
| A Short Hike | ✅ Builds and runs flawlessly       |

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

- **Keep your builds private.** In a public repository, workflow logs and
  artifacts may be visible to others, and the artifact contains an IPA built
  from your game dump. Run your own builds in a private fork.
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
- **Download step fails** — make sure `BASE_URL` (and `UPDATE_URL`, if
  used) is a link `gdown` can download without interactive sign-in, and
  that `base_format` matches the actual file.
- **Decryption/decompression fails** — your `PROD_KEYS` secret must contain
  the complete, unmodified contents of your `prod.keys`.
- **Build fails partway** — download the artifact and check `build.log`;
  the failure may be an NXNative compatibility issue with that game.

## Credits

- [NXNative](https://github.com/mianmuhammadse/nxnative-nobc) by
  mianmuhammadse — the actual porting/build tooling this workflow runs.
  This repository is only a GitHub Actions wrapper around it.
- [`nsz`](https://github.com/nicoboss/nsz) and
  [`gdown`](https://github.com/wkentaro/gdown), used during the build.

## License and disclaimer

The workflow and documentation in this repository are available under the
[MIT License](LICENSE). That license covers only this repository's own
contents — it does not grant any rights to NXNative, Nintendo material, or
any game.

This is an unofficial, personal project. It is not affiliated with or
endorsed by Nintendo, Apple, NXNative's authors, or the creators or
publishers of any game. Use it only with games and keys you have legally
dumped from hardware and media you own, and respect the laws that apply
where you live.
