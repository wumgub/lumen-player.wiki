## The Settings window

Open it with **⚙** in the top-right corner.

| Section | Setting | Saved when |
|---|---|---|
| **Appearance** | Theme chips, including the ✏️ on Custom for the [theme editor](Themes#the-theme-editor) | instantly |
| | **Visualizer frame rate**: Full / 30 fps / 15 fps ([details](Visualizers#frame-rate-and-cpu-use)) | instantly |
| **Balance volume** | On/off: play every song at about the same loudness ([details](Playback-and-the-queue#balance-volume)) | instantly |
| **Listening stats** | Record listening on/off, and **Clear history** ([details](Listening-stats#privacy-and-clearing-history)) | instantly |
| **Discord Rich Presence** | On/off and Application Client ID ([details](Discord-Rich-Presence)) | when you close Settings |
| **Edit Metadata** | On/off, off to start with: also write your edits into the song files ([details](Editing-your-library#writing-edits-into-your-files)) | instantly |
| **Debug overlay** | On/off ([details](#debug-overlay)) | instantly |
| **About** | Your version, and **Check for updates** | n/a |

Close Settings with **Done**, Esc, or by clicking outside it.

### Debug overlay

Shows how much CPU, GPU and memory Lumen is using, at the right end of the title bar (in the
bottom-right corner in immersive mode, and the top-left corner over a full-window video, just
right of the window buttons on a Mac). It updates once a second and
counts everything Lumen does, playback included.

- **CPU** is a percentage of one core, like Activity Monitor or `top`, so it can go above 100%
  on a multi-core machine.
- **GPU** is the share of the GPU's time spent on Lumen's drawing and video. On Windows it's
  the busiest engine, like Task Manager; on Linux it needs a driver that reports per-app GPU
  time (amdgpu, Intel, nouveau and most others do), otherwise it says n/a.
- **MEM** is the memory figure your OS's own monitor shows for Lumen.

It's off by default and costs nothing while off.

The Android app has one too, at the bottom of **Settings → About**. It shows **CPU** (again a
percentage of one core) and **MEM** (the memory Android counts against Lumen) in a small pill
just under the status bar, over every screen. Playback runs inside the app, so decoding and the
visualizer are included. Phones don't report per-app GPU use, so there's no GPU figure.

### Check for updates

This compares your version number with the newest release on GitHub. Lumen doesn't update
itself. If there's a newer version, the link takes you to its release page to download the
installer (or pull and rebuild if you run from source). Pre-releases (betas) are skipped.

On Debian, Ubuntu and Mint, if you installed the `.deb`, there's nothing to download: it
set up Lumen's apt repository, so the new version comes with your other updates in
Software Updater or `sudo apt update && sudo apt upgrade`. Lumen says so instead of
showing the link.

## Where Lumen keeps things

Everything lives in one folder per user:

| OS | Folder |
|---|---|
| macOS | `~/Library/Application Support/Lumen` |
| Windows | `%APPDATA%\Lumen` |
| Linux | `~/.config/Lumen` |

A copy built from source uses the same folder. Start it with `--db <file>` to give it a
library of its own.

Inside it:

| What | Where |
|---|---|
| The library: songs, tags, embedded cover art, your edits, notes, playlists, custom album covers, listening history, folder list, Discord settings | `library.db` (plus `library.db-wal` and `library.db-shm` while Lumen is open) |
| Look and feel: theme, custom theme, album-art tinting, visualizer choice/on-off/frame rate, Art/Video choice, volume | also `library.db` (the `uiPrefs` setting) |

Versions before 1.0 kept the look-and-feel settings in a `Local Storage/` folder, and left a
few other browser folders (`Cache`, `GPUCache` and so on) next to the library. 1.0 copies the
settings over the first time it starts; after that you can delete everything in the folder
except the `library.db` files.

`library.db` includes a copy of every song's embedded cover art, so with a big library it can
reach a few hundred MB. That's normal.

## Backing up

Quit Lumen, then copy the whole folder above somewhere safe. To restore, quit Lumen and put the
folder back.

Your music files aren't in there, just Lumen's index of them. A restored library only works if
the music is at the same paths as before, because songs are matched by their full file path.

## Moving to a new computer

Copy the folder across as above. If your music ends up at a different path on the new machine
(a different username, a different drive letter), add the new folder and rescan. Lumen
recognises the songs by file name and length and moves them over with their edits, notes,
playlists and stats ([how](Your-library#moving-and-renaming-files)). Keeping the same path is
still the safest.

## Starting over

To wipe the library completely: quit Lumen, then delete `library.db`, `library.db-wal` and
`library.db-shm` from the folder above. Next launch starts empty. Add your folders again.

That removes **everything** in the first row of the table above: edits, notes, playlists,
covers, stats, folders and Discord settings. Your themes and other look-and-feel settings stay,
because they're in local storage. Delete the whole folder to reset those too.
