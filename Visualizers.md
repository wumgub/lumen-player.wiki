The top of the Now Playing panel is a live visualizer that reacts to whatever's playing.

## The three styles

Switch between them with the tabs at the bottom of the visualizer (in immersive mode, the round
buttons by the exit button):

| Visualizer | Looks like |
|---|---|
| **Spectrum Bars** | 64 glowing bars rising from the bottom, low notes on the left and high on the right, with little caps that fall slowly from each peak |
| **Waveform** | An oscilloscope line across the middle with a faint mirrored echo. It gets taller as the music gets louder. |
| **Radial** | 96 bars around a circle that slowly rotates. Its glowing core pulses with the bass. |

Colours come from your [theme](Themes). The Glass theme tints them from the current song's
album art. Your pick is remembered.

On Android, the style is picked in **Settings → Visualizer → Style**, which shows all three
side by side, moving. While music plays they follow it; otherwise they play a made-up beat so
you can see what each looks like. Now Playing keeps just the visualizer itself (tap it for
full screen), and its **Cover | Visualizer** switch.

## Turning it off

The small **switch in the top-left corner** of the visualizer turns it off completely. Nothing is
drawn, which saves CPU and battery. Flip it back to turn it on. This is remembered too.

## Immersive mode

Click the **expand** icon in the visualizer's top-right corner, or press **f**, to blow the
visualizer up to fill the whole window. Along the bottom you get the song title and artist and
previous / play-pause / next. Top right, next to the collapse button, a small pill holds the
on/off switch and a round button for each visualizer (bars, wave, radial). **Esc**, **f** again,
or the collapse button takes you back.

(If a [music video](Music-videos) is showing, **f** fills the window with the video instead.)

## Frame rate and CPU use

By default the visualizer redraws as often as your screen refreshes, which can be 120 times a
second on a ProMotion Mac. To lighten it, go to **⚙ Settings → Appearance → Visualizer frame
rate** and choose **30 fps** or **15 fps**. It takes effect immediately.

Lumen also slows it down automatically, whatever the setting:

| Situation | Redraws per second |
|---|---|
| Playing, window visible | your setting (Full / 30 / 15) |
| Paused | 15 |
| Window hidden or minimised | 4 |
| Switched off | 0 |

### On Android

The Android app runs at **30 fps** by default. You can pick 60, 30 or 15 in **Settings →
Visualizer → Frame rate**. **Glow** in the same section turns off the soft blurred light
behind the visualizer (Android 12 and newer). The visualizer looks flatter without it, but it
uses a lot less battery.

It only works while you can see it. The visualizer stops completely when the queue, the full
screen visualizer or Settings covers Now Playing, when you go back to your library, and for
Settings' previews once you scroll past them. When the music is paused, it stops redrawing as
soon as the bars have fallen.
