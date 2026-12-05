How Lumen is put together, for anyone who wants to change it. Installing Rust and
libmpv is covered in the
[main README](https://github.com/wumgub/lumen-player#build-it-yourself).

Lumen is a native Rust app. Up to v0.2.5 it was an Electron + React app; that code is
still in the git history if you want to see where something came from.

## Stack

- **[egui](https://github.com/emilk/egui)** through eframe, on OpenGL (glow), for the
  whole interface
- **libmpv** for playing audio and video, through a small hand-written FFI
- **symphonia** + **realfft** for the visualizer's audio analysis
- **rusqlite** (bundled SQLite) for the library, **lofty** for tags and art
- **souvlaki** for media keys and the OS "Now Playing" widget, **rfd** for file pickers
- **resvg** for the icons, which are SVGs drawn at whatever size they're needed

## Layout

```
Cargo.toml             the workspace (the version number lives here)
app/                   the `lumen` binary
  src/main.rs          command-line flags, window setup
  src/app.rs           LumenApp: state, the per-frame loop, shortcuts, media keys, presence
  src/library.rs       what the library views show, sorting, the scan thread
  src/art.rs           cover decoding on a worker thread, the Glass backdrop blur
  src/palette.rs       theme tokens → colours, accent colours taken from album art
  src/prefs.rs         UI preferences (and the one-time import from the Electron app)
  src/fonts.rs         font loading (SF Pro's optical sizes on macOS, a fallback for every script)
  src/video.rs         mpv's video drawn into a texture inside egui's paint pass
  src/viz.rs           the three visualizers
  src/ui/              one file per part of the window, plus widgets.rs and the icons
  build.rs             puts the icon into the Windows .exe
crates/
  lumen-core/          the library: db.rs, scanner.rs, fold.rs, stats.rs, theme.rs
  lumen-playback/      mpv/ (FFI), player.rs, queue.rs, analyzer.rs
  lumen-discord/       Rich Presence over Discord's local socket
packaging/             the Windows installer script and the Linux .desktop file
scripts/              bundle-macos.sh (a self-contained Lumen.app), screenshots.sh
build/                 icons and the Discord asset
docs/screenshots/      the README images
```

## Running and testing

```bash
cargo run --release      # needs libmpv: `brew install mpv` on macOS
cargo test --workspace   # the database, queue rules, a real mpv, the analyzer, Discord
```

`cargo run` opens your real library. To try things without touching it (or your
speakers), the app takes a few flags:

| Flag | Does |
|---|---|
| `--db <file>` | use this database instead (point it at a *copy* of `library.db`) |
| `--ao null` | play silently |
| `--play <title>` / `--seek <seconds>` | start a song, and jump into it |
| `--view songs\|artists\|albums\|stats\|album:<name>` | open on a view |
| `--theme <id>` | start with a theme |
| `--open settings\|queue\|theme-menu\|immersive\|editor\|sleep` | open a panel |
| `--sleep <minutes>` | start the sleep timer (fractions work, so `--sleep 0.2` pauses after 12 s) |
| `--screenshot <png> --frames <n>` | draw n frames, save a screenshot, quit |

The screenshot flags are how the UI gets checked without clicking through it by hand.

### README screenshots

`scripts/screenshots.sh` (macOS, needs ffmpeg) retakes the three images in
`docs/screenshots/`. It makes up a small library (generated tones, tagged, with gradient
covers), scans it into a throwaway database with the `scan_folder` example in
`lumen-core`, and screenshots the app in a few themes. Edit the `ALBUMS` list or the `shot`
lines to change what's shown.

`scripts/screenshots.sh <library.db>` uses a real library instead. It works on a copy, leaves
out every song without a cover, and shows the three biggest albums. The current README
images were taken this way.

## The database

One SQLite file, `library.db`, in the data folder (see
[Settings and your data](Settings-and-your-data)), in WAL mode with foreign keys on. It's
the same file and schema the Electron app used, which is why upgrading carries
everything over. New columns are added by small `PRAGMA table_info` checks in
`Library::open`; there's no migration framework.

| Table | Holds |
|---|---|
| `tracks` | one row per file: `path` (unique), tags, `duration`, `hasArt`, `addedAt`, plus `locked`, `albumPos`, `note`, `isVideo`, and Balance volume's `loudness` (LUFS), `peak` and `loudnessKey` (the file's `size:mtime` when measured) |
| `art` | embedded art, one per track |
| `album_covers` | per-album cover overrides, keyed by album **name**: `source = 'track'` (another track's art) or `'custom'` (the image itself) |
| `playlists` / `playlist_tracks` | playlists and their order |
| `folders` | the scanned folders |
| `settings` | key/value strings: `statsEnabled`, `discord*`, and `uiPrefs` (JSON: theme, visualizer, volume…) |
| `plays` | the listening log: `track_id`, `played_at`, `seconds`, `counted` |

### Edits and the lock bitmask

Edits are written straight into `tracks` and protected by `locked`: `1` title, `2`
artist / album artist, `4` album. A rescan keeps any locked field and refreshes the rest
from the tags. `note` and `albumPos` are never written by the scanner. A rescan also
never resets a duration to 0: some files don't say how long they are, so the player
measures them the first time they play and saves that (`set_duration`).

### Grouping and search

- The "effective artist" is the album artist if there is one, else the artist.
- Albums group by name; tracks with no album aren't listed as one.
- Search matches title, artist, album and note through `fold()`, a SQL function
  registered on the connection (NFKD, combining marks stripped, lower-cased), because
  SQLite's own `LIKE` only folds ASCII. Typed `%` and `_` match literally.

### Scanning

`scanner::scan` walks every folder (skipping dot-files and anything unreadable), reads
tags with lofty in parallel (rayon), and upserts in batches. Files lofty can't read are
still added, named after the file.

Before anything is written, `match_moves` pairs tracks whose file is gone with files the
database hasn't seen: same file name (and length within a second, when both are known), or
else same title and a known length. Ties go to the candidate sharing the most trailing
folder names with the old path; a tie there is skipped. A pair just gets its `path`
updated (`move_track`), so plays, playlist rows, art and edits stay attached to the id.

Then tracks whose files are gone are removed, except
that a scan that finds no files at all removes nothing, so an unplugged drive can't
empty the library.

## Playback

`Player` (in `lumen-playback`) owns one mpv instance and runs its event loop on a
thread. mpv's playlist holds at most two entries: what's playing and what's planned
next, which is what makes playback gapless. Anything the user does (a new queue, ⏭,
jumping in the queue) loads the song fresh and plans the next one again. Repeat-one is
mpv's `loop-file`. Volume goes up to 150%; mpv's volume curve is cubic, so the slider
value is converted with a cube root.

`Queue` holds the order, shuffle and repeat rules, including shuffle's history (⏮
goes back to what actually played, ⏭ after that goes forward again). It has its own
tests.

**Balance volume.** `lumen_playback::loudness` measures a file's EBU R128 integrated
loudness and sample peak: symphonia decodes and the `ebur128` crate measures, and anything
symphonia can't decode (Opus, the odd MP3) is decoded by a second mpv with `ao=pcm` to
a temporary WAV, which is then measured the same way. (Reading FFmpeg's `ebur128` filter
results through `af-metadata` would be simpler, but it segfaults libmpv 0.37, Ubuntu's.) `app/src/balance.rs` runs that on one thread,
songs about to play first, and stores the result on the track with the file's
`size:mtime`, so only changed files are measured again. The player keeps a map of
track id → gain (`loudness::gain`: to −16 LUFS, within ±12 dB, and never boosted past
−1 dBFS peak) and folds the current song's gain into mpv's `volume` on every song
change, including the gapless `StartFile`. The Android app does the same with
MediaCodec and its own R128 code (`playback/Loudness.kt`).

**Edit Metadata.** Edits always go to the database first (and get their `locked` bit, as
before). With the setting on, the UI also sends a target (some track ids, an album or an
artist) to `app/src/metadata.rs`, a thread that re-reads each track and calls
`lumen_core::tags::write`. That copies the file to a hidden `.name.lumen-tmp.ext` beside it,
sets title / artist / album artist / album (and the album's chosen cover, if it has one) in
every tag lofty finds, adding the format's primary tag if there's none, saves, and renames
the copy over the original. Failures are retried every 15 s, up to 20 times. Because only the
tags changed, the worker moves the track's `loudnessKey` to the file's new `size:mtime` so
Balance volume doesn't measure it again. Never test this on your real files: copy some into a
temp folder and point a copied `library.db` at them.

Listening time for the stats only grows during forward playback, so pauses and seeks
don't count. A listen of 5 s or more is saved; it counts as a play once it reaches half
the song or 4 minutes, whichever is shorter.

### Video

mpv draws video through its OpenGL render API into a texture Lumen owns. `video.rs`
registers that texture with egui once and queues a paint callback just before the
image, so mpv renders inside egui's own paint pass with the GL context current. While
no video is on screen Lumen sets `vid=no`, so mpv stops decoding it.

## Visualizers

mpv doesn't hand out the audio it plays, so `analyzer.rs` runs a second, lightweight
decoder (symphonia) over the same file, keeping a little audio decoded around mpv's
playback position. `Spectrum` turns it into the numbers Web Audio's `AnalyserNode`
gave the Electron app (2048-point FFT, Blackman window, smoothing 0.8, −100 to −30 dB),
so the visualizers in `viz.rs` draw the same way they always did.

The app only redraws when it needs to: at the frame-rate cap while the visualizer is
running, and a few times a second otherwise.

## Themes

`lumen_core::theme` has the presets and the token list, and reads and writes the
`{"lumenTheme":1,…}` text that the Android app shares. `palette.rs` turns tokens into
colours. Glass and Blackout take their accents from the current cover
(`extract_accents`), and Glass draws the cover blurred behind everything (`art.rs`).

## Discord presence

`lumen-discord` speaks the desktop Discord app's socket protocol directly: a
little-endian u32 opcode (0 handshake, 1 frame, 2 close, 3 ping, 4 pong), a u32 length,
then JSON. It looks for `discord-ipc-0`…`9` in `$XDG_RUNTIME_DIR` / `$TMPDIR` / `/tmp`
(plus the Flatpak and Snap folders on Linux), or `\\?\pipe\discord-ipc-N` on Windows.

Everything runs on one thread. Updates are debounced 250 ms and sent at least 2 s
apart, always with the latest state. If Discord goes away it reconnects with backoff
from 2 to 15 s; a request with no answer in 10 s drops the connection, and a Discord
error is retried after 5 s. The tests run it against a fake Discord, including one that
quits and comes back.

## Coming from the Electron app

Users upgrading lose nothing:

- the library file is shared, so songs, edits, playlists, covers and stats are already there
- on first launch `prefs.rs` reads the Electron app's localStorage (Chromium keeps it in
  LevelDB, read here from a copy) for the theme, custom colours, visualizer, frame-rate
  cap, volume and Art/Video choice
- the Windows installer runs the Electron version's uninstaller first (silently), so
  there's only one Lumen; the Linux `.deb` replaces the old `lumen-player` package; on a
  Mac the new `Lumen.app` simply replaces the old one

## Releasing

1. Bump `version` in the root `Cargo.toml` and commit.
2. Tag it and push the tag: `git tag v1.0.1 && git push origin v1.0.1`.
3. `.github/workflows/native.yml` builds and tests on macOS (arm64), Windows and Linux,
   then publishes a release with the `.dmg`, the `-Setup.exe`, the `.deb` and the
   AppImage. A tag with a suffix (`v1.1.0-beta.1`) becomes a pre-release, which the
   update check ignores.

Every push to `main` runs the same builds without publishing; the packages are kept as
run artifacts, so that's an easy way to try a build on a machine you don't develop on.

How each platform is packaged:

- **macOS**: `scripts/bundle-macos.sh` copies libmpv and everything it links into the app
  with dylibbundler, and signs it ad hoc. Not notarised, hence the first-launch prompt.
- **Windows**: libmpv comes from shinchiro's mpv dev builds. CI makes an MSVC import
  library from the DLL's exports, then NSIS packages `lumen.exe` and `libmpv-2.dll`
  (`packaging/windows/lumen.nsi`). It installs per user, no admin needed.
- **Linux**: built inside a `debian:12` container, so the binary only needs Debian 12's
  glibc and runs on Debian 12 and 13, Ubuntu 24.04 and newer, and Mint. The `.deb` uses
  the system's libmpv, and its `Depends:` line comes from `dpkg-shlibdeps`, which gets the
  package names right on both sides of Debian's t64 rename. The AppImage carries its own
  libmpv, through linuxdeploy.

### The apt repository

The `.deb` installs `/usr/share/keyrings/lumen-archive-keyring.gpg` and
`/etc/apt/sources.list.d/lumen.sources` (both in `packaging/linux/`), which point apt
at `https://wumgub.github.io/lumen-player/apt`. After a stable release,
`.github/workflows/apt-repo.yml`:

1. Downloads the `.deb` from the newest three stable releases.
2. Writes the index with `apt-ftparchive`.
3. Signs it with the key in the `APT_SIGNING_KEY` secret.
4. Deploys it to GitHub Pages.
5. Installs Lumen from the live repository in Debian 12, Debian 13 and Ubuntu 24.04
   containers, and checks that the binary finds all its libraries.

To rebuild the repository without a release, run the workflow by hand from the Actions
tab. The private key's backup lives outside the repo; if it's ever lost, a new key means
everyone has to install the next `.deb` by hand once.
