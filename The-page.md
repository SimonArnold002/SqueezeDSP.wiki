![The top of the page](images/overview.png)

## Top bar

- **Title**, the player's name and the plugin's version. The dot beside them is green while the page is in touch with the server, and red (with the reason) when it is not.
- **Classic interface** switches to the standard Material version (see [Getting started](Getting-started#two-interfaces)).
- **Back** returns to Material. It is only there when the page is open on its own; inside Material, close the dialog instead.

Under the title, one button per player: choose which player's settings you are looking at. A greyed name is a player that is not connected.

The page follows Material's light or dark theme, and fits a phone.

![The page in the light theme](images/light.png)

## DSP and Exact track length

- **DSP** turns all processing on or off for this player. Off, the player plays exactly as it would without SqueezeDSP: none of its rules are used. A new player starts with DSP off.
- **Exact track length** sends each track's exact length at its start. This can help a UPnP or bridged player that gets stuck at the end of a track to move on. It is on by default; it belongs to the player, so a preset or Reset leaves it alone.
- **Reset** puts this player's sound settings back to their defaults (preamp, EQ, FIR, crossfeed and the rest). It keeps how the player is fed: output, sample rate converter and DSD settings, and Exact track length.

## Signal path

![The signal path](images/signal-path.png)

What the player is doing now, read from the server every two seconds:

| Row | Shows |
|---|---|
| (track) | The title and artist playing, or *Not playing* / *Paused* |
| **Processing speed** | How many times faster than real time SqueezeDSP is running. Anything above 1× keeps up; the higher, the more headroom your server has |
| **Source** | The track's format, rate and bit depth |
| **SRC** | The sample rate converter's filter and the rate it converts to, or *Bypassed* when the track is already at that rate |
| **DSP** | The rate the DSP runs at, and its precision (64-bit float) |
| **Output** | What goes to the player: FLAC or WAV, its bit depth and rate, or DSD and the modulator |
| **Stages** | Each process in the chain (decode, DSP, encode) and its share of the whole server's CPU at real time |
| **Clipping** | The last track's output peak, and one dot per recent track (oldest first): green fine, orange close to full scale, red clipped, pale too quiet. Lower the **Preamp** if you see red. **Clear Log** empties the list |
| **Debug log** | Writes the engine's debug lines to `squeezedsp.log`, for every player, from the next track. Leave it off unless you are chasing a problem |

If the signal path says *SqueezeDSP is not in this player's signal path*, see [Troubleshooting](Troubleshooting).

## Tabs

| Tab | For |
|---|---|
| **Presets** | Saving and loading named settings (below) |
| [**DSP**](DSP-tab) | Preamp, ReplayGain, delay, balance, width, loudness |
| [**SRC**](SRC-tab) | The sample rate converter: upsampling to PCM or DSD |
| [**PCM**](PCM-tab) | What a PCM stream goes out as: FLAC or WAV |
| [**DSD**](DSD-tab) | How DSD is decoded and made |
| [**PEQ**](PEQ-tab) | Parametric EQ, filter import, headphone EQ |
| [**Convolution**](Convolution-tab) | Room correction with an FIR (impulse) file |
| [**Crossfeed**](Crossfeed-tab) | Headphone crossfeed |

The page remembers the tab you were on. While DSP is off for the player, each tab says so: its settings apply once DSP is on.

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

A preset leaves **Exact track length** as it is: that belongs to the player, not to the sound.
