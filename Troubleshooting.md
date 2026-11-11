## Installing and opening

**macOS says Lumen "can't be opened", "Apple could not verify…", or is "damaged".**
Lumen isn't signed with a paid Apple certificate, so you need to allow it once. The
[main README](https://github.com/wumgub/lumen-player#install) has step-by-step instructions, including the
`xattr -cr /Applications/Lumen.app` fix for "damaged".

**Windows says "Windows protected your PC".**
Click **More info → Run anyway**. You only need to do this once.

**The Linux AppImage won't start.**
Make it executable (`chmod +x Lumen-*.AppImage`) and install FUSE 2
(`sudo apt install libfuse2` / `sudo pacman -S fuse2`).

**There's no Mac download for my Intel Mac.**
The release is Apple silicon only. Intel Macs need to
[build from source](https://github.com/wumgub/lumen-player#build-it-yourself).

## Library and scanning

**A song shows 0:00 for its length.**
Some files just don't say how long they are (it happens with some `.m4a` files).
Lumen works out the real length the first time the song plays and remembers it;
rescans don't reset it. (Versions before 1.0 left these at 0:00.)

**Rescan library is greyed out.**
There are no folders yet. Add one with the **＋** next to *Folders* first.

**I added music but it isn't showing up.**
Lumen doesn't watch for new files. Click **Rescan library**. Also check that:
- the files are inside one of the folders listed in the sidebar (subfolders count)
- they have a [supported extension](Your-library#supported-formats)
- neither the files nor a folder above them starts with a `.`

**Songs from a cloud folder (OneDrive, iCloud…) are missing, slow to scan, or won't play.**
They're probably online-only placeholders. Set the folder to always stay on the device and let
it download fully, then rescan ([more](Your-library#cloud-folders-onedrive-icloud-drive-dropbox)).

**A song is listed but plays silence, or won't play.**
- The file may have moved or been deleted since the last scan. Rescan.
- The codec inside might not be playable (ALAC, ProRes, HEVC…), even if the extension is
  supported. See [formats](Your-library#supported-formats).

**Everything is "Unknown Artist", or the titles are filenames.**
The files have no tags. Fix them in a tag editor (Mp3tag, MusicBrainz Picard, Kid3…) and
rescan, or edit them in Lumen ([Editing](Editing-your-library)).

**Some names show up as empty boxes.**
Lumen borrows fonts from your system for scripts other than Latin, Greek and Cyrillic. Macs and
Windows come with fonts for nearly everything. On Linux, install the Noto fonts
(`sudo apt install fonts-noto fonts-noto-cjk` on Debian/Ubuntu) and restart Lumen.

**One album shows up as two.**
The songs have slightly different album names (`Этажи` vs `Etazhi`, a trailing space, different
capitals). Rename one to match the other exactly and they'll merge
([Renaming](Editing-your-library#renaming)).

**Two different albums have been merged into one.**
They have the same album name. Rename them apart, for example *Greatest Hits (Kino)* and
*Greatest Hits (ABBA)*. Note that renaming changes every song on the album, so first move the
songs from one artist onto a new album with **Add to album…**.

**Songs from a folder I removed are still there.**
Removing a folder only stops future scans. The songs stay while their files exist
([more](Your-library#removing-music)).

**My edits, notes or play counts disappeared for some songs.**
The files were probably moved or renamed on disk, so Lumen treats them as new songs
([more](Your-library#moving-and-renaming-files)).

## Search

**Searching doesn't find a song I know is there.**
Search looks at the title, artist, album and note only, not the file name or the folder. If the
tags are odd, add a [note](Browsing-and-search#notes) with the words you'd search for.

## Playback

**A track sits at the end and doesn't move on to the next one.**
This was fixed in 0.2.3. Update to the latest release.

**Next/previous keyboard shortcuts don't work on Windows/Linux.**
Use **Ctrl ←/→** (before 0.2.6 they used the Windows key, which the system grabs).

**The volume is way too loud or distorted.**
The volume slider goes up to 150%. Anything past about two-thirds of the slider is a boost.

**The music video only shows the cover.**
Switch the **Art | Video** toggle under the picture to *Video*. If it's on Video and still shows
nothing, the video codec probably isn't supported ([formats](Music-videos#formats-that-work)).

## Visualizer

**The visualizer is using a lot of CPU or battery.**
Cap it at 30 or 15 fps under **⚙ Settings → Appearance**, or turn it off with the switch in its
top-left corner ([more](Visualizers#frame-rate-and-cpu-use)).

**The visualizer is flat.**
It only moves while something is actually playing. If it's still flat during playback, check
it isn't switched off (the switch in the top-left corner) and that the volume isn't at 0.

## Discord

**Presence isn't showing.**
Go down this list:
1. The **desktop** Discord app is running and signed in (not the browser version).
2. Your status isn't **Invisible**.
3. **User Settings → Activity Privacy → Share your detected activities** is on.
4. In Lumen, presence is switched on, the Application ID is pasted, and you closed Settings afterwards.
5. Check from a friend's view. You often can't see your own activity.

**The progress bar on Discord is wrong after skipping around in a song, or runs past the end on
repeat.**
Fixed in 0.2.6. Presence is now re-sent after every seek and repeat-one loop.

**It only works if I quit Discord and Lumen and open them both again.**
**Or: it worked, then stopped after Discord restarted.**
Fixed in 0.2.6. Before that, Lumen often didn't notice Discord quitting or restarting, which
Discord does by itself whenever it updates. Presence then stayed off until Lumen was restarted
too. Now Lumen notices right away and reconnects within about 15 seconds of Discord coming back.

**The picture next to my presence is blank.**
Upload an image called exactly `lumen` under **Rich Presence → Art Assets** in the developer
portal, and give it a few minutes ([setup](Discord-Rich-Presence#2-add-the-artwork-recommended)).

## Settings

**"Check for updates" says there's an update, but I have the newest release.**
Versions before 0.2.6 compared commits rather than releases, so docs changes set it off.
Update once and it'll compare against releases from then on.

## Running from source

**The build fails with "library not found for -lmpv" (or `mpv.lib`).**
libmpv isn't installed, or the linker can't see it. On macOS run `brew install mpv`; on
Debian/Ubuntu `sudo apt install libmpv-dev`. On Windows, set `MPV_LIB_DIR` to the folder
with `mpv.lib` and `libmpv-2.dll` in it (see the
[README](https://github.com/wumgub/lumen-player#prerequisites)).

**It runs, but my whole library is there and I wanted to test something.**
`cargo run` uses your real library. Pass `-- --db <copy of library.db>` to use a copy
instead, and `--ao null` to keep it quiet. The
[Development guide](Development-guide#running-and-testing) lists the other flags.

## Still stuck?

[Open an issue](https://github.com/wumgub/lumen-player/issues) with:
- your OS and Lumen version (**⚙ Settings → About**)
- what you did, what you expected, and what happened instead
- if you can, the terminal output. Start Lumen from a terminal to see it: on macOS run
  `/Applications/Lumen.app/Contents/MacOS/lumen`
