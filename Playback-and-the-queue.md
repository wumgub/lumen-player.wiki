## The transport bar

Along the bottom of the window, from left to right:

- **What's playing**: art, title, and "artist — album". Click the title or the album to open
  the song's album, or the artist to open their page. They underline when you point at them.
  (A song with no album has a plain title.) You can also select and copy any of it: drag across
  the text (or double-click a word, triple-click a line) and press **⌘C** (Ctrl+C). A drag
  doesn't count as a click, so it won't take you anywhere. A name that's cut off shows in full
  when you point at it. Right-click the title for a short menu: **Copy** copies the song's
  title, and the playlists below it add the song to one.
- **⤨ Shuffle** (lit when on)
- **⏮ Previous**
- **⏯ Play / Pause**
- **⏭ Next**
- **↻ Repeat**: click to cycle **off → all → one**. It's lit for *all* and shows a little "1" for
  *one*.
- **The seek bar**, with elapsed time and length. Drag or click it to jump.
- **☾ Sleep timer**, lit while one is running ([details](#sleep-timer))
- **☰ Queue**, with a badge showing how many songs are up next
- **🔊 Mute** and the **volume slider**

## How the buttons behave

**Previous**: if you're more than 3 seconds into a song, it goes back to the start of it.
Press it again (within 3 seconds) to go to the song before.

**Next / end of song**:

| Repeat | Shuffle off | Shuffle on |
|---|---|---|
| Off | Plays the next song in the queue. Stops after the last one. | Plays a random song from the queue (or retraces songs you went back over, see below) |
| All | Next song, and loops back to the top after the last one | Random song, forever (same) |
| One | The current song repeats when it ends. Pressing **Next** still moves on. | Same |

Shuffle picks a random song from the queue each time, never the one that just played. It's
not a shuffled order that goes through each song once, so a song can come up again before
others have played.

With shuffle on, **Previous** goes back to the song that actually played before this one, and
pressing it again keeps going back through everything shuffle has played. Once there's nothing
earlier, it restarts the current song. After going back, **Next** first replays those same
songs going forward, like a browser's back and forward buttons, and only then picks new random
ones. Turning shuffle off and on, or starting a different list, starts the history fresh.

Shuffle and repeat reset to off when you restart Lumen.

## Volume

The slider goes past normal, up to **150%**, which helps with quiet recordings. Anything over
100% is a boost and can distort loud tracks. **Mute** sets the volume to 0. Clicking it again
sets it back to 90%, not to where you were before. Your volume is remembered between sessions.

### Balance volume

Some songs are mastered much louder than others, so without help you end up turning the volume
down for one song and back up for the next. **Balance volume** (in **⚙ Settings**, on by
default) evens that out: every song plays at about the same loudness.

- Lumen measures each song's average loudness once, in the background, and remembers it. On a
  computer that takes well under a second a song, so a few hundred songs are done in a few
  minutes. Settings shows how far it's got. Songs that haven't been measured yet play as they are.
- Each song is then turned up or down by one fixed amount for the whole song, so its quiet and
  loud parts keep the same contrast. It's not a compressor squashing the music.
- Loud songs come down more often than quiet ones go up, because a quiet song can only be turned
  up so far before it would distort. Lumen never turns a song up past that point, and never by
  more than 12 dB either way. Overall things may sound a little quieter than before, so you might
  want the volume slider a bit higher.
- If you replace or edit a file, it gets measured again.
- The volume slider still works as normal on top.

The Android app has the same setting, under **Settings → Playback**.

## Sleep timer

The sleep timer pauses the music after a while, for falling asleep to an album. Click the
**☾** moon in the transport bar and pick **15 minutes**, **30 minutes** or **1 hour**, or type
your own length in the box and press **Start** (or Enter). The box takes plain minutes (`45`)
or hours and minutes (`1h30`, `1:30`, `1.5h`).

- While it runs, the moon is lit, and pointing at it (or opening it again) shows how long is
  left. Picking a different length starts it again from now.
- Over the last 15 seconds the music fades out slowly, then pauses. Your volume is put back
  straight after, so the next time you press play it's at the normal level.
- It counts real time, whether or not anything is playing, like a phone's timer. If you pause
  yourself before it runs out, it simply ends without doing anything.
- **Turn off** at the bottom of the menu cancels it (and puts the volume back if it was already
  fading).
- It isn't saved: quitting Lumen cancels it.

On Android it's in Now Playing's **⋮** menu → **Sleep timer…**, with the same three choices
and a **Custom** box. While it runs, "Pauses in 12:34" shows under the top bar; tap it to
change or turn off the timer. It keeps going with the screen off or the app in the
background.

## The queue

The queue is the list of songs Lumen is working through.

- **Clicking a song in any list replaces the queue** with that whole list, starting at the song
  you clicked. **Play all** does the same from the top. Clicking a song in the
  [Stats](Listening-stats) leaderboard queues just that one song.
- **Play next** (song menu) slots songs in straight after the current one.
- **Add to queue** (song menu, or the bar when several are ticked) adds them to the end.
- If nothing is playing, either of those starts playing the songs immediately.

Click **☰** in the transport bar to open the queue panel:

- Songs already played are dimmed, and the current one is highlighted.
- **Click** any song to jump to it.
- **×** removes a song. Removing the one that's playing skips to whatever was next.
- **Clear upcoming** removes everything after the current song.

Click outside the panel to close it. The queue isn't saved, so it starts empty each time you
open Lumen.

On Android, the queue is in Now Playing's **⋮** menu (top right), alongside **Sleep timer…**,
**Add to playlist**, **Edit song…**, **Show in album** and **Show artist** for the song that's
playing.

## Media keys and the OS

Lumen works with your keyboard's media keys **⏯ ⏮ ⏭**, headphone buttons, and the system
"Now Playing" controls (Control Centre on macOS, the media overlay on Windows, MPRIS on Linux).
Those show the title, artist, album, art and a scrubber.

## Keyboard shortcuts

See [Keyboard shortcuts](Keyboard-shortcuts).
