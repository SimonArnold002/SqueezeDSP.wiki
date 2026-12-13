**Squeeze DSP (Gipsy SRC Version)** provides room correction, equalisation and sample-rate conversion for Lyrion Music Server (LMS), set up per player. It is a fork of Jonathan Fox's [SqueezeDSP](https://github.com/Foxenfurter/SqueezeDSP), with its own DSP engine, upsampler and DSD decoder and encoder.

![The SqueezeDSP page on a desktop](images/overview.png)

## What it does

| Feature | What it does |
|---|---|
| DSP per player | On or off for each player; a player with DSP off plays exactly as if the plugin were not installed |
| Parametric EQ | Peak, shelf and pass filters, with a live response graph; imports REW filter files |
| Headphone EQ | Finds your headphones in the AutoEQ database and imports their correction filter |
| Room correction | Convolution with your own FIR (impulse) WAV files, with a strength control |
| Preamp, balance, width, delay | Level, left/right balance, stereo width and per-channel delay |
| Loudness | Bass and treble lift for listening at lower volume |
| ReplayGain | Applied in the engine at 64-bit precision, with a Spotify level match |
| Crossfeed | Four strengths for headphone listening |
| Sample Rate Converter | Upsamples every track to your DAC's best rate, as PCM or as DSD |
| Upsampling filters | 41 filters by name, length and phase, separate for CD-rate and hi-res sources |
| DSD | Our own decoder (DSD to PCM) and modulator (PCM to DSD); native DSD out for players that take it |
| Output | 24-bit FLAC; 24-bit WAV for players that read a WAV header (4 GB per track at most: about 4 h at 44.1/48 kHz, 2 h at 88.2/96, 62 min at 176.4/192, 31 min at 352.8/384, 15 min at 705.6/768 kHz); or DSD (DSD64 to DSD512) for players that take native DSD |
| Presets | Save, load and delete named settings |
| Signal path | Shows what is playing, every stage, the processing speed and clipping |
| One page, every screen | Opens inside Material; the tabs down the left on a desktop or tablet, one column on a phone |

## Pages

- [Installation](Installation) and [Getting started](Getting-started)
- [The page](The-page): layout, players, DSP Engine, clipping, signal path, saving, presets
- The tabs: [DSP](DSP-tab) · [SRC](SRC-tab) · [PCM](PCM-tab) · [DSD](DSD-tab) · [PEQ](PEQ-tab) · [Convolution](Convolution-tab) · [Crossfeed](Crossfeed-tab) · [Debug](Debug-tab)
- [Filter guide](Filter-guide)
- How it works: [The upsampler](The-upsampler) · [DSP on DSD](DSP-on-DSD)
- [Limitations](Limitations)
- [Troubleshooting](Troubleshooting)

## Credits

SqueezeDSP is Jonathan Fox's (Foxenfurter), MIT licensed, itself descended from Hugh Pyle's InguzEQ. This fork is Simon Arnold's (CrystalGipsy). Support links for both are at the foot of the page.
