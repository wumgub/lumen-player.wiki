You can fix names, build albums and change covers without touching your files. **Out of the
box, every edit here only changes Lumen's own library**; the tags inside the music files stay
as they were. Other apps won't see your changes, and your edits in Lumen won't be undone by the
files. If you'd rather your edits go into the files too, turn on
[Edit Metadata](#writing-edits-into-your-files).

## Editing one song

Right-click a song (or click its **⋯**) → **Edit song…**. One box has all of it:

- **Title**
- **Artist**: changes the artist of **this song only**. Handy for files that came without an
  artist tag: they all start out as *Unknown Artist*, and renaming *Unknown Artist* in the
  Artists view would rename every one of them at once. Clear the box to put it back to
  *Unknown Artist*.
- **Album**: type an album name. Albums you already have that match are listed underneath, to
  pick instead of typing it out; a name that doesn't exist yet makes a new album. Clear the box
  to take the song off its album.
- **Note**: a searchable note ([more on notes](Browsing-and-search#notes))

**Save** (or **Enter**, or **⌘ Enter** / Ctrl Enter while typing a note) keeps the changes;
**Cancel** or **Esc** drops them. Only the fields you actually changed are saved, so the rest keep
following the file's tags when you rescan.

## Renaming

| Rename | How | Effect |
|---|---|---|
| A song | Right-click → **Edit song…** | Changes that one song's title (or its artist, album or note) |
| An artist | Open the artist and click the ✏️ next to their name, or hover their card in *Artists* and click ✏️ | Changes the name on **every** song by them |
| An album | Open the album and click the ✏️ next to its title, or hover its cover in *Albums* and click ✏️ | Changes the album name on **every** song on it |

In the rename box, **Enter** saves and **Esc** cancels. Saving the same name, or an empty one,
does nothing.

Some things to know:

- **Renaming an album or artist to a name that already exists merges them.** Rename the
  album *Etazhi* to *Этажи*, and if there's already an *Этажи*, the songs all end up together
  as one album. That's an easy way to merge an album that got split across two spellings.
- Renaming an artist changes the album artist where a song has one, and the plain artist where
  it doesn't. That's the same name the *Artists* view groups by.
- **A custom cover follows the album when you rename it.** If you rename into an album that
  already has its own custom cover (a merge), that album's cover is kept.

## Making an album

Songs that came without an album tag (or with the wrong one) can be put on an album by hand.
That album can be one that already exists or a brand-new one.

**One song**: right-click it → **Edit song…** and type the album name in **Album**.

**Several songs at once**:

1. Find the songs. *Songs* with a search, or the folder they're in, works well.
2. Click **Edit** at the top of the list and tick each song.
3. Click **Add to album…** in the bar at the bottom.

In the box that opens, start typing:

- pick an existing album from the list to add the songs to it, or
- click **Create album "…"** (or press **Enter**) to make a new album with exactly that name.

The album shows up in *Albums* right away.

**Taking a song off an album**: right-click → **Remove from album**. The song goes back to having
no album, and it stays that way after a rescan even if the file has an album tag.

## Track order

An album plays in disc-then-track-number order by default. To set your own order:

1. Open the album.
2. Click **Edit**. The sort switches to *Track order* if it wasn't already.
3. Drag songs by the **⠿** handle to where you want them.
4. Click **Done**.

The new order is saved immediately and is used whenever the album is sorted by *Track order*
(which is the default). It's also what decides the album's [default cover](#album-covers).

Dragging only works when the album is sorted by *Track order* and there's no search text. A
song added to the album later goes to the end. Moving a song off the album and back again resets
its position.

## Album covers

By default an album's cover is the embedded art of its first song (in track order) that has
any. If no song on the album has art, you get a colourful placeholder with a disc icon.

To change it, hover the cover (in *Albums*, or at the top of the album's page) and click the
small 🖼 button. You get three choices:

| Choice | Does |
|---|---|
| **Custom image…** | Pick an image file (JPG, PNG, WebP, GIF or BMP). A copy is saved inside Lumen's library, so moving or deleting the original afterwards is fine. |
| **Choose from a song…** | Use the art from any song in your library. Search by title, artist or album. Handy when only one song on an album has art, or for a single's art on an album. |
| **Reset to default** | Go back to the first song's art |

The album cover is what Lumen shows in *Albums* and at the top of the album's page. Song rows, the
Now Playing panel and the transport bar still show each song's **own** embedded art. The Glass
theme's tinting and the OS "Now Playing" widget use the song's art too.

## What survives a rescan

Lumen remembers which fields you've changed and never overwrites them from the file's tags:

| Edit | Survives a rescan? |
|---|---|
| Song title | ✅ |
| Artist name | ✅ |
| Album (renaming it, adding songs to it, removing songs from it) | ✅ |
| Track order | ✅ |
| Album cover | ✅ (and it moves with the album if you rename it) |
| Notes | ✅ (scans never touch notes) |

Fields you haven't edited keep updating from the file. If you retag the genre or year in
another app, the next rescan picks it up.

Moving files around your folders is fine too: a rescan recognises a moved song and keeps its
edits. A file that's renamed *and* retagged can't be followed, and comes back as a new song
with its original tags ([more](Your-library#moving-and-renaming-files)).

## Writing edits into your files

**Settings → Edit Metadata** (off to start with) makes Lumen also write your edits into the
songs' own tags, so Finder, other players, your phone and anything else you copy the files to
see them too. While it's on:

| Edit in Lumen | Written to the file |
|---|---|
| Song title, artist (Edit song…, or renaming an artist) | Title, artist and album artist |
| Album (renaming it, adding songs to it, removing songs from it) | Album |
| Album cover (Custom image… or Choose from a song…) | Embedded as the front cover of every song in the album |

Things to know:

- It only writes edits you make **after** turning it on. Older edits stay in Lumen only
  until you touch that song or album again.
- Notes, track order and playlists stay in Lumen; they have no place in a file's tags.
- **Reset to default** on a cover can't take back a cover that was already written in.
- An artist of *Unknown Artist* clears the artist tag rather than writing those words.
- The music itself is never re-encoded: only the tags change, so the sound is bit-for-bit the
  same and [Balance volume](Playback-and-the-queue#balance-volume) doesn't have to measure the
  song again.
- Lumen writes to a copy next to the file (a hidden `.name.lumen-tmp.mp3`) and swaps it in at
  the end, so a crash or a full disk never leaves a half-written song.
- Music videos are left alone.
- If a file can't be written (read-only, or locked by Windows because it's playing), Lumen
  keeps trying every 15 seconds for a few minutes, and **Settings → Edit Metadata** says which
  file and why.

Every format Lumen plays can be tagged this way (MP3, FLAC, M4A, Ogg, Opus, WAV, AIFF and
more), and every kind of tag already in the file is updated, ID3v1 included.

## Undoing edits

There's no undo button and no "reset to file tags" option yet. To undo a rename, rename it
back. To get the file's own tags back for everything, [start the library over](Settings-and-your-data#starting-over).
That also loses notes, playlists and stats, though.
