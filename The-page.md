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

The **Signal** tab shows what the player is doing now, read from the server every two seconds:

| Row | Shows |
|---|---|
| (track) | The title and artist playing, or *Not playing* / *Paused* |
| **Processing speed** | How many times faster than real time SqueezeDSP is running. Anything above 1× keeps up; the higher, the more headroom your server has |
| **Source** | The track's format, rate and bit depth |
| **SRC** | The sample rate converter's filter and the rate it converts to, or *Bypassed* when the track is already at that rate |
| **DSP** | The rate the DSP runs at, and its precision (64-bit float) |
| **Output** | What goes to the player: FLAC or WAV, its bit depth and rate, or DSD and the modulator |
| **Stages** | Each process in the chain (decode, DSP, encode) and its share of the whole server's CPU at real time |

If it says *SqueezeDSP is not in this player's signal path*, see [Troubleshooting](Troubleshooting).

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

Saving while a track plays re-opens it through the new settings, from where it was, so you hear the change at once.

## Presets

![The Presets tab](images/tab-presets.png)

A preset is a named copy of a player's settings, shared by every player.

- **Load** applies the preset chosen in the list to this player, straight away.
- **Save as** saves this player's current settings under the name you type.
- **Delete** removes the chosen preset (it asks first).

A preset leaves **Exact length** as it is: that belongs to the player, not to the sound.
