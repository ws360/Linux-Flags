# Linux-Flags

`lɪnʊks@FlagForge:~#`

**FlagForge — rsync, tar, cp & scp commands, explained.** A single-page web app for building Linux file-copy and archive commands without memorizing flags.

## What it does

- **Pick up to ten flags** for `rsync`, `tar`, `cp` or `scp` (54, 52, 29 and 21 flags), with search and category filters.
- **See the command build live**, with short flags grouped (`-avz`) and `tar`'s `-f` always placed last (`-czvf archive.tgz`).
- **Read what it does** in plain English: a summary of the whole command plus a line for each flag and path.
- **Fill in paths and values**, including a REMOTE (`user@host`) for rsync, tar and scp. Values with spaces or special characters are quoted automatically.
- **Get warnings** for risky choices, such as `--delete` without a dry run or `cp`/`scp` overwriting without asking.
- **Switch to long flags** (`--archive --verbose`) for scripts, and copy with one click.
- **Monitor progress** with rsync's `--info=progress2`, `pv` for tar, `progress` for cp, or scp's built-in meter.
- **Get the matching restore or unpack command**, plus a "check what's inside first" command.

## Run it

Nothing to install or build. Open [`index.html`](index.html) in a browser.

Your selections are saved in your browser (localStorage), separately for each site you open the app from.

## Guides

- [Overview](docs/flagforge-overview.md)
- [How to use it](docs/flagforge-how-to-use.md)
- [Interactive app](docs/flagforge-app.md)

## Host it on GitHub Pages

1. In this repo, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Pick the `main` branch and the `/ (root)` folder, then click **Save**.

After a minute or two the app is live at `https://ws360.github.io/Linux-Flags/`.

> GitHub Pages on a **private** repo needs a paid GitHub plan (Pro, Team or Enterprise). On a free plan, make the repo public first.

## Source

> **Edit FlagForge in LabTime, not here.** `index.html` and `docs/` are synced automatically from [LabTime](https://github.com/ws360/LabTime) by its [Sync FlagForge to Linux-Flags](https://github.com/ws360/LabTime/actions/workflows/sync-flagforge.yml) workflow, and changes made directly in this repo are overwritten on the next sync. This README is not synced.

FlagForge comes from [LabTime](https://github.com/ws360/LabTime) (`flagforge.html`), where FlagForge is also shown at [Linux / FlagForge](https://ws360.github.io/LabTime/#doc-flagforge). The full commit history stays in LabTime: `git log --full-history -- flagforge.html`.
