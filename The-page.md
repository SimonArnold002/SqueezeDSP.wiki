![The SqueezeDSP page on a desktop](images/overview.png)

## Layout

On a desktop, a laptop or a tablet on its side, the page has two cards side by side:

- **On the left:** **DSP Engine** (on or off for this player) and, under it, the tabs.
- **On the right:** the chosen tab. Along the top: the info icon and the status dot, **Clipping** with **Clear**, and **Reset**.

On a phone, or any screen held upright, the page is one column: the info icon, the status dot and **Reset** at the top, then **Clipping**, **DSP Engine**, a row of tabs (swipe it, or use the arrow at its end, for the rest) and the chosen tab.

![The page on a phone](images/phone.png)

The page follows Material's light or dark theme.

![The page in the light theme](images/light.png)

## The player

Inside Material, the settings are for the player named in the dialog's title (**SqueezeDSP • Living Room**): tap the title to switch to another player, and use Material's back arrow to close the page.

Opened on its own in a browser (`http://<your-server>:9000/squeezedsp`), the page has its own **Player** list instead, and on a phone a **Back** button to Material.

## The top of the page

- **The info icon** opens this wiki.
- **The dot** is green while the page is in touch with the server, and red (with the reason) when it is not. **Saved** shows beside it for a moment after a save.
- **Clipping** shows the last track's output peak (*None: peak −4.0 dBFS*, or *Clipped: peak +0.3 dBFS* in red), then one dot per recent track, oldest first: green fine, orange close to full scale, red clipped, pale too quiet. Lower the **Preamp** on the [DSP tab](DSP-tab) if you see red. **Clear** empties the list.
- **DSP Engine** turns all processing on or off for this player. Off, the player plays exactly as it would without SqueezeDSP: none of its rules are used. A new player starts with DSP off.
- **Reset** puts this player's sound settings back to their defaults (preamp, EQ, FIR, crossfeed and the rest). It keeps how the player is fed: output, sample rate converter and DSD settings, and **Exact length**.

## Signal

![The signal path](images/signal-path.png)

The **Signal** tab shows the track playing and what happens to it on its way to the player, read from the server every two seconds. It stays on the playing track until the next one starts:

| Row | Shows |
|---|---|
| (track) | The title and artist playing, or *Not playing*, *Paused* or *Buffering* (the server is waiting for the stream) |
| **Processing speed** | How many times faster than real time SqueezeDSP is running, counting only its own work, so a stream that arrives slowly doesn't lower it. Anything above 1× keeps up; the higher, the more headroom your server has. Shown only while playing |
| **Source** | The format, rate and bit depth SqueezeDSP takes in |
| **SRC** | The sample rate converter's filter and the rate it converts to. Not shown when the track is already at that rate or the converter is off |
| **DSP** | The parts that are on, in the order they run: Delay, Convolution, Loudness, PEQ, Headroom, Replay Gain, Balance, Width, Crossfeed, each gain with its value. A mono track has no Balance, Width or Crossfeed |
| **Output** | What goes to the player: FLAC or WAV, its bit depth and rate, or DSD and the modulator |

Each process's share of the server's CPU is on the [Debug tab](Debug-tab) (**Stages**). With DSP off for the player, the tab says *DSP is off for this player.* and nothing else. If a track plays and it shows no rows, see [Troubleshooting](Troubleshooting#the-signal-tab-shows-no-rows-while-a-track-plays).

## Tabs

| Tab | For |
|---|---|
| **Signal** | What is playing and how (above) |
| **Presets** | Saving and loading named settings (below) |
| [**DSP**](DSP-tab) | Preamp, ReplayGain, delay, balance, width, loudness |
| [**SRC**](SRC-tab) | The sample rate converter: upsampling to PCM or DSD |
| [**PCM**](PCM-tab) | What a PCM stream goes out as: FLAC or WAV |
| [**DSD**](DSD-tab) | How DSD is decoded and made |
| [**PEQ**](PEQ-tab) | Parametric EQ, filter import, headphone EQ |
| [**Convolution**](Convolution-tab) | Room correction with an FIR (impulse) file |
| [**Crossfeed**](Crossfeed-tab) | Headphone crossfeed |
| [**Debug**](Debug-tab) | The engine's debug log, and Exact length |

The page remembers the tab you were on. While DSP is off for the player, each sound tab says so: its settings apply once DSP is on.

## Saving

- A **switch** or a **choice button** saves at once.
- A **slider** or a **number** waits. The tab then shows a red **Save** at its foot, with *Not saved: settings will be lost unless you save now*. **Save** saves everything waiting, on any tab.
- Leaving the page with settings not saved asks first: **Save**, **Don't save** or **Cancel**.

![A change waiting for Save](images/not-saved.png)

Saving while a track plays re-opens it through the new settings, from where it was, so you hear the change at once. A track that cannot seek (APE, MPEG-4 SLS, Musepack or MOV files, or a stream such as Radio Paradise interactive) starts again from the beginning ([Limitations](Limitations)).

## Presets

![The Presets tab](images/tab-presets.png)

A preset is a named copy of a player's settings, shared by every player.

- **Load** applies the preset chosen in the list to this player, straight away.
- **Save as** saves this player's current settings under the name you type.
- **Delete** removes the chosen preset (it asks first).

A preset leaves **Exact length** as it is: that belongs to the player, not to the sound.
