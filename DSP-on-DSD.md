How SqueezeDSP applies the DSP to DSD, step by step. The settings are on the [DSD tab](DSD-tab) and the [SRC tab](SRC-tab); the figures for each choice are in the [filter guide](Filter-guide).

DSD cannot be equalised as it stands. Each sample is a single bit, on or off, millions of times a second, and the music lives in how dense the ons are. Any DSP on DSD therefore takes three steps, each written from scratch for SqueezeDSP:

1. **Decode:** turn the bits into multi-bit samples and remove DSD's ultrasonic noise.
2. **DSP:** EQ, room correction, loudness, ReplayGain and crossfeed on those samples.
3. **Modulate:** turn the result back into 1-bit DSD.

The two routes differ in the rate the DSP runs at. The **DXD route** (the default) brings the music down to 352.8 kHz. The **Native route** keeps it at the DSD rate itself, 2.8224 MHz for DSD64, and never goes down to a PCM rate.

![The DXD route and the Native route](images/dsd-routes.svg)

## The DXD route (default)

The DSP runs at 352.8 kHz (DXD), or at 176.4 kHz if that **DSP rate** is chosen to save CPU. These steps are SqueezeDSP's own decoder, used for DSF files. A DFF is decoded by ffmpeg and a WavPack DSD file by wvunpack; both then join this route at the DSP.

1. **Decoder, first stage.** The DSD rate comes down to 352.8 kHz. The bits are read a byte at a time through lookup tables, which keeps it fast. This stage is flat to 80 kHz and removes everything that would fold back into the band, by 160 dB.
2. **Decoder, second stage: the low-pass and gain.** One filter at 352.8 kHz removes DSD's noise above the **Low-pass** (24, **30** or 50 kHz, or None) and, when the file goes out as PCM, applies the **Gain** (**0** or +6 dB). Every choice stays flat to 20 kHz. With the DSP rate 176.4 kHz, the rate then halves.
3. **The DSP** runs on 64-bit floating-point samples at that rate, as for any PCM track.
4. **The modulator** takes the result back up to the DSD rate and makes 1-bit DSD (below).

The decoder keeps its place to the sample: a seek lands exactly, and a gapless album joins bit for bit. DSD's own 0 dB (50% modulation) reads as −6 dBFS, which is why +6 dB brings DSD level with PCM tracks.

## The Native route

Native is a choice for fast computers; DXD stays the default. The music stays at the DSF file's own DSD rate from start to finish:

1. **Read.** Each bit becomes a sample of +1 or −1, still at the DSD rate (2.8224 MHz for DSD64, 11.2896 MHz for DSD256). Nothing is filtered or brought down.
2. **The integrator.** A low-pass filter, run at the DSD rate, removes DSD's noise and turns the ±1 samples into a smooth multi-bit signal.
    - **Where it cuts:** the same **Low-pass** setting (24, **30** or 50 kHz). With None it cuts at 80–100 kHz.
    - **Its shape (Integrator):** **Linear**, Intermediate, Minimum or Non-ringing. Non-ringing never rings, with a gentle slope 3 dB down at the cut. Only Native can offer it: nothing is brought down to a lower rate, so the noise it lets through cannot fold back into the music.
3. **The DSP at the DSD rate.** EQ, room correction (the FIR is converted to the DSD rate and keeps its level), loudness, ReplayGain and crossfeed all run at millions of samples a second.
4. **The modulator** makes 1-bit DSD again at the source's own rate, or at a higher DSD rate when the converter asks for one.

Native brings its own integrator shapes, wider bands and the source's own rate out. It is a choice of character, not a claim that it measures better.

**It is heavy.** On an Apple M3 with a FIR it runs DSD64 at 2.7× real time and DSD256 at 0.49×, which cannot keep up. A Mac mini M6 runs DSD256 at 2×. **Processing speed** on the Signal tab must stay above 1×.

### When Native isn't used

With the DSP rate on Native, these tracks still take the DXD route, with the DSP at 352.8 kHz:

- **DFF and WavPack DSD files.** Native is for DSF files only.
- **DSD out at a lower rate than the file's own.** The converter's **DSD rate** is lower than the file's: a DSD256 file going out as DSD64, for example. SqueezeDSP can keep the DSP's result at the file's DSD rate or raise it, but cannot yet bring it down to a lower DSD rate.

| File | DSD rate out | The DSP runs at |
|---|---|---|
| DSD64 | DSD64 or higher | DSD64 (Native) |
| DSD128 | DSD128 or higher | DSD128 (Native) |
| DSD128 | DSD64 | 352.8 kHz |
| DSD256 | DSD256 or higher | DSD256 (Native) |
| DSD256 | DSD64 or DSD128 | 352.8 kHz |

The track plays normally with all your DSP, but the **Integrator** setting has no part in it. The converter's DSD rate starts at DSD64, so check it if you use Native with DSD128 files and higher.

**To keep Native for every DSF file,** set **DSD sources** to **Source rate** on the [SRC tab](SRC-tab), or choose a **DSD rate** at least as high as your files', if your player and DAC can play it.

The **Signal** tab shows what a track is really getting: its **SRC** row says *Native* and the DSD rate, or 352.8 kHz.

## The modulator

Both routes end in SqueezeDSP's own modulator, written from the published papers. It takes no code from SoX or any other modulator, and does two jobs.

**1. Up to the DSD rate.** A polyphase interpolator raises the samples to the DSD rate: ×8 from 352.8 kHz to DSD64, for example. It is flat to a quarter of its input rate (88.2 kHz from 352.8 kHz) and removes the images by 120 dB, far below the modulator's own noise there. On the Native route at the source's rate there is nothing to raise.

**2. Down to one bit.** A 7th-order sigma-delta loop picks each bit so that the bits follow the music. The error each bit makes is pushed up above the music, where DSD carries its noise.

| Modulator | What it is | Noise added in the audio band (DSD64, PCM source) |
|---|---|---|
| **Standard** | The classic noise-shaping design | −133 dB |
| CLANS | Built for stability; quieter than Standard at every rate | −143 dB |
| Adaptive | A design of its own at DSD64; exactly Standard from DSD128 up | −144 dB |

For scale, a CD's own noise floor is about −98 dB. The [filter guide](Filter-guide) has every rate.

- **Two tunings, picked for you:** one for PCM sources and one for DSD sources. DSD recordings can peak higher (SACD allows +3.1 dB), so their tuning leaves more room.
- **Stability:** a sigma-delta loop can run away if pushed too hard. The input is held just under that level, and so is any peak the interpolator makes between samples. In every test, at every rate and with every modulator, no loop ran away.
- **Exact length:** the result is a DSF stream of exactly the track's length, so gapless albums join cleanly.

## Choices for DSD files

With the [Sample Rate Converter](SRC-tab) **Off**, the DSD tab's **Output** decides:

- **DSD to PCM:** decoded and played as PCM.
- **DSD to DSD:** a DSF file is decoded, goes through the DSP, and is made into DSD again at its own rate. A DFF plays as PCM.

With the converter set to **DSD**, **DSD sources** decides:

| DSD sources | What happens to a DSD file |
|---|---|
| **Upsample** | Through the DSP and out at the converter's DSD rate |
| Source rate | Through the DSP and out at its own DSD rate. Always decoded and re-encoded, even with no DSP setting in use |
| Untouched | Plays exactly as with SqueezeDSP off: no decoding and no DSP |

## Speed

Times real time; 1× just keeps up.

| Route, DSD to DSD | Machine | DSD64 | DSD128 | DSD256 |
|---|---|---|---|---|
| DSP at DXD, with a FIR | Apple M3 | 10.8× | 6.9× | |
| Native, with a FIR | Apple M3 | 2.7× | 1.3× | 0.49× |
| Native, no FIR | Apple M3 | 7.1× | 3.3× | 1.6× |
| Native | Mac mini M6 | | | 2× |

## Limits

- DSF is fully supported; DFF and WavPack DSD files are untested.
- A DST-compressed DFF is decoded by ffmpeg.
- DSD at 48 kHz-family rates (3.072 MHz and its multiples) is not supported.
- DSD out needs a player that plays DSD natively.

Defaults are in bold.
