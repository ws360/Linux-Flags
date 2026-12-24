<p align="center">
  <a href="https://linux-flags.workstation360.net/"><img src="assets/flagforge-logo.svg" alt="lɪnʊksForge logo" width="128"></a>
</p>

# Linux-Flags

**A Workstation360 project** · [Live app](https://linux-flags.workstation360.net/) · [LabTime](https://labtime.workstation360.net/)

`lɪnʊks@d'Forge:~#`

**lɪnʊksForge — rsync, tar, cp & scp commands, explained.** A single-page web app for building Linux file-copy and archive commands without memorizing flags.

## The Workstation360 family

Linux-Flags and LabTime are both built and maintained by **Workstation360 (WS360)**. They share the same lɪnʊksForge app.

| Project | What it is | Site | Repo |
|---|---|---|---|
| **LabTime** | Workstation360's lab documentation hub: hands-on Linux and cloud lab guides (lɪnʊksCave, cloudCave), with lɪnʊksForge built in. | [labtime.workstation360.net](https://labtime.workstation360.net/) | [ws360/LabTime](https://github.com/ws360/LabTime) |
| **Linux-Flags** | lɪnʊksForge on its own: the rsync, tar, cp & scp command builder as a standalone app. | [linux-flags.workstation360.net](https://linux-flags.workstation360.net/) | [ws360/Linux-Flags](https://github.com/ws360/Linux-Flags) |

lɪnʊksForge is developed in LabTime and published here automatically (see [Where the app is maintained](#where-the-app-is-maintained)).

## What lɪnʊksForge does

- **Pick up to ten flags** for `rsync`, `tar`, `cp` or `scp` (54, 52, 29 and 21 flags), with search and category filters.
- **See the command build live**, with short flags grouped (`-avz`) and `tar`'s `-f` always placed last (`-czvf archive.tgz`).
- **Read what it does** in plain English: a summary of the whole command plus a line for each flag and path.
- **Fill in paths and values**, including a REMOTE (`user@host`) for rsync, tar and scp. Values with spaces or special characters are quoted automatically.
- **Get warnings** for risky choices, such as `--delete` without a dry run or `cp`/`scp` overwriting without asking.
- **Switch to long flags** (`--archive --verbose`) for scripts, and copy with one click.
- **Monitor progress** with rsync's `--info=progress2`, `pv` for tar, `progress` for cp, or scp's built-in meter.
- **Get the matching restore or unpack command**, plus a "check what's inside first" command.

## Use it

- **Online:** [linux-flags.workstation360.net](https://linux-flags.workstation360.net/), or inside LabTime at [d'Forge / Linux-Flags](https://labtime.workstation360.net/#doc-linux-flags).
- **Offline:** download [`index.html`](index.html) and open it in a browser. Nothing to install or build.

Your selections are saved in your browser (localStorage), separately for each site you open the app from.

## Guides

- [Overview](docs/flagforge-overview.md)
- [How to use it](docs/flagforge-how-to-use.md)
- [Interactive app](docs/flagforge-app.md)

## Where the app is maintained

> **Edit lɪnʊksForge in LabTime, not here.** `index.html` and `docs/` are synced automatically from [LabTime](https://github.com/ws360/LabTime) by its [Sync lɪnʊksForge to Linux-Flags](https://github.com/ws360/LabTime/actions/workflows/sync-flagforge.yml) workflow, and changes made directly in this repo are overwritten on the next sync. This README is not synced.

The app's source in LabTime is `flagforge.html`, and its full commit history stays there: `git log --full-history -- flagforge.html`.

This repo is published with GitHub Pages from the `main` branch, `/ (root)` folder.

## License

Code is under the [MIT License](LICENSES/MIT.txt). Guides are under [CC BY-NC 4.0](LICENSES/CC-BY-NC-4.0.txt): share them with credit, not commercially. Names, logos and most images are not licensed. Details: [LICENSE.md](LICENSE.md).

---

© Workstation360 (WS360) · [LabTime](https://labtime.workstation360.net/) · [Linux-Flags](https://linux-flags.workstation360.net/)
