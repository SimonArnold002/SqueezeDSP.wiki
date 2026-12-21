The **Sample Rate Converter** takes every track to a rate of your choosing before it reaches the player, using SqueezeDSP's own upsampler (64-bit floating point). Three settings for **Convert to**:

| Convert to | What happens |
|---|---|
| **Off** | Each track goes out at its own rate. PCM tracks are unchanged; for DSD files, the [DSD tab](DSD-tab)'s **Output** setting chooses PCM or DSD |
| **PCM** | Every track, DSD included, goes to the player's top PCM rate |
| **DSD** | Every PCM track is converted to DSD at the **DSD rate** you choose. What happens to DSD files is set by **DSD sources** (below). Only offered for players that play DSD natively |

A track already at the target rate skips the converter (the Signal tab then shows no SRC row).

## Convert to PCM

![SRC set to PCM](images/tab-src-pcm.png)

| Control | Choices | What it does |
|---|---|---|
| **Target rate** | Per family · Player max | **Per family**: a 44.1 kHz-family track goes to the player's top 44.1-family rate (352.8 kHz, say) and a 48 kHz-family track to its top 48-family rate (384 kHz): each stays in its own family. **Player max**: every track goes to the one highest rate the player takes. The rates for this player are shown beside it |
| **Max rate** | No limit · 768 · 384 · 192 · 96 kHz | Caps the target, for a DAC that reports more than it handles well, or a server that cannot keep up |
| **Filter, 44.1/48 kHz sources** | 41 filters | The upsampling filter for CD-rate tracks (default **Kaiser · Short · Intermediate 80%**) |
| **Filter, hi-res sources** | 41 filters | The filter for 88.2 kHz and higher (default **Kaiser · Short · Linear**) |

With FLAC output the highest rate is 384 kHz; with WAV output (the [PCM tab](PCM-tab)) up to 768 kHz.

## Convert to DSD

![SRC set to DSD](images/tab-src-dsd.png)

| Control | Choices | What it does |
|---|---|---|
| **DSD rate** | DSD64 · DSD128 · DSD256 · DSD512 | The DSD rate out. All four are always offered: choose the highest your player and DAC take (check its manual), since a rate it cannot play will not play |
| **DSD sources** | Upsample · Source rate · Untouched | What happens to a DSD file. **Upsample**: converted to the DSD rate above, and goes through the DSP. **Source rate**: stays at its own DSD rate and goes through the DSP. It is always decoded and re-encoded to DSD, even when no DSP setting is in use. **Untouched**: plays exactly as it would with SqueezeDSP off: no decoding and no DSP |
| **Filter, 44.1/48 kHz sources** / **Filter, hi-res sources** | 41 filters | As for PCM, but their own: the filters that take a PCM track up before the modulator |

DSD is a 44.1 kHz-family format, so a 48 kHz-family track is converted across families on the way. The DSP runs at the [DSD tab](DSD-tab)'s **DSP rate**, and the modulator is the one chosen there.

**DSD sources** is fully supported for DSF files; DFF and WavPack DSD files are untested.

## The filters

Each filter is named by its **shape**, **length** and **phase**: for example *Gaussian · Medium · Intermediate 80%*.

- **Shapes:** Kaiser (Short, Long, Extra-long) and Gaussian (Short, Medium, Long) remove everything above the track's own band. Half-band, Slow roll-off and Non-ringing let some through, traded for a gentler sound.
- **Phase:** Linear rings evenly before and after a sharp sound; Minimum has no ringing before it; Intermediate is in between; Intermediate 80% and 70% sit nearer linear.
- **Length:** a short filter rings for the least time; a long one keeps more of the top of the band flat.

None is "best": they are choices of character, to pick by ear. The **Filter guide** link beside them opens the [filter guide](Filter-guide), with each filter's figures. How the upsampler is built: [The upsampler](The-upsampler).

## When the converter is not offered

- *This player does not report its highest sample rate, so it cannot be upsampled.*
- *This LMS gives SqueezeDSP no way to pick the rate of each track, so upsampling is unavailable.*
- *Not for a smaller stream (MP3, Opus or Ogg Vorbis)*: a player limited to MP3 by LMS's **Bitrate Limiting**, or one that asks for a smaller stream, is not upsampled.
- **DSD** is only offered for a player that takes native DSD.
