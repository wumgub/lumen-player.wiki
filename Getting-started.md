If you haven't installed Lumen yet, grab it from the
[releases page](https://github.com/wumgub/lumen-player/releases/latest). The
[main README](https://github.com/wumgub/lumen-player#install) walks through the one-time "unknown developer" prompt on
each platform.

On Debian, Ubuntu or Mint, the `.deb` is the one to get: after installing it once, updates
come through apt with everything else. You can also add the repository first and install
with `sudo apt install lumen`; the three lines are in the
[README](https://github.com/wumgub/lumen-player#install).

## First launch

Lumen opens with an empty library. To fill it:

1. In the left sidebar, find **Folders** and click the **＋** next to it.
2. Pick the folder your music lives in. You can select more than one folder in the dialog.
3. Lumen scans it straight away. A progress bar at the bottom of the sidebar shows
   "Finding files…" and then "Scanning 120/800" while it reads each file.

When it finishes, your songs show up under **Songs**. Click any song to start playing.

Big libraries take a little while the first time, because Lumen reads the tags and cover art
of every file. Later rescans are quicker but still re-read every file (see
[Your library](Your-library#what-a-rescan-does)).

## The window

```
┌────────────────────────────────────────────────────────────────────────────┐
│ Lumen                                    🔍   [Theme ▾]   ⚙               │  title bar
├────────────┬────────────────────────────────────────────┬──────────────────┤
│ Songs      │                                            │  visualizer      │
│ Artists    │    the current view                        │                  │
│ Albums     │    (a song list, an album grid, stats…)    ├──────────────────┤
│ Stats      │                                            │  cover / video   │
│            │                                            │  title           │
│ Playlists ＋│                                            │  artist          │
│ Folders   ＋│                                            │  album           │
│            │                                            │                  │
│ [Rescan]   │                                            │                  │
├────────────┴────────────────────────────────────────────┴──────────────────┤
│ art  Title — Artist     ⤨  ⏮  ⏯  ⏭  ↻   0:42 ━━━━━━━━━━ 3:51    ☰  🔊 ━━   │  transport bar
└────────────────────────────────────────────────────────────────────────────┘
```

- **Title bar**: search (the magnifying glass), the theme picker, and ⚙ Settings.
- **Sidebar**: the main views, your playlists, your music folders, and the
  **Rescan library** button. Underneath that is a count of songs and artists.
- **Main area**: whatever view you've picked.
- **Now Playing panel** (right): the visualizer on top, then the current song's cover (or its
  video), title, artist and album. Click the title or album to open the album, and the artist
  to open their page; the transport bar's names work the same way. Drag across any of them to
  select and copy the text.
- **Transport bar** (bottom): what's playing, the playback buttons, the seek bar, the queue
  button, mute and volume.

The window can't be made smaller than 900 × 600.

## On Android

The Android app lives in its own repo,
[lumen-android](https://github.com/wumgub/lumen-android). The easiest way to get it
is [Obtainium](https://github.com/ImranR98/Obtainium), which installs it from the
GitHub releases and tells you when there's an update: tap **Add App**, paste
`https://github.com/wumgub/lumen-android`, and you're done. Turn on **Include
prereleases** for that app if you want the betas too.

You can also download `Lumen-*.apk` from the
[releases page](https://github.com/wumgub/lumen-android/releases/latest) and install
it by hand. Updates install over the top. If you're coming from 0.4.5 or older,
uninstall it once first: those builds were each signed with a different key, so
Android says the package "conflicts with an existing package".

## Next steps

- Tags missing or wrong? See [Editing your library](Editing-your-library).
- Make some [playlists](Playlists).
- Pick a [theme](Themes) or make your own.
- Show what you're playing on [Discord](Discord-Rich-Presence).
