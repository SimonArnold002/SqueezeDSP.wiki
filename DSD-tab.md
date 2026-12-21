![The DSD tab](images/tab-dsd.png)

How SqueezeDSP handles DSD: its own **decoder** turns DSD into PCM for the DSP, and its own **modulator** (the encoder) turns the result back into DSD.

## Output

With the [Sample Rate Converter](SRC-tab) **Off**, **Output** decides what a DSD file goes out as:

| Output | What happens |
|---|---|
| **DSD to PCM** | The file is decoded and plays as PCM, in the format set on the [PCM tab](PCM-tab) (FLAC or WAV) |
| **DSD to DSD** | A DSF file is decoded, goes through the DSP, and is made into DSD again at its own rate, sent as a DSF stream. Only for players that play DSD natively; a DFF file plays as PCM |

With the converter on PCM or DSD, the converter decides, and this choice is greyed.

## Decoder

| Control | Choices | What it does |
|---|---|---|
| **Low-pass** | 24 kHz · **30 kHz** · 50 kHz · None | DSD carries strong noise above the audio band; the low-pass removes it before the DSP and the DAC see it. 30 kHz is recommended, 24 kHz is conservative, 50 kHz keeps more of the ultrasonics. None passes the noise on |
| **Gain** | **0** · +6 dB | DSD plays 6 dB below PCM. +6 dB brings it level with your PCM tracks. Only for DSD going out as PCM: DSD to DSD keeps the file's own level |
| **Integrator** | **Linear** · Intermediate · Minimum · Non-ringing | Only with the DSP rate **Native**: the shape of the low-pass at the DSD rate. Linear rings evenly before and after a sharp sound; Intermediate rings a little before; Minimum not at all before; Non-ringing never rings, with a gentle slope (3 dB down at the low-pass frequency) |

## Encoder

| Control | Choices | What it does |
|---|---|---|
| **Modulator** | **Standard** · CLANS · Adaptive | How DSD is made. **Standard**: the classic noise-shaping design. **CLANS**: built for stability, with less noise in the audio band than Standard at every rate. **Adaptive**: a design of its own at DSD64, the quietest there; at DSD128 and up it is exactly Standard. All three ran every test with no instability |
| **DSP rate** | **DXD (352.8 kHz)** · 176.4 kHz · Native | The rate the DSP runs at between the decoder and the modulator. **DXD** keeps the most of the source. **176.4 kHz** takes less CPU, for a slower server. **Native** runs the DSP at the DSF file's own DSD rate, with no PCM stage at all |

![The DSD tab with the DSP rate Native](images/tab-dsd-native.png)

**Native needs a fast computer:** a fast multi-core desktop Intel processor or an Apple Silicon Mac. A Mac mini (M-series) runs Native at DSD256 in and out at 2× real time. Watch **Processing speed** on the Signal tab: it must stay above 1×.

**Native isn't used when DSD goes out at a lower rate than the file's** (the converter's **DSD rate** on the [SRC tab](SRC-tab) set below it): that track's DSP runs at 352.8 kHz. [When Native isn't used](DSP-on-DSD#when-native-isnt-used) says how to keep it.

The [filter guide](Filter-guide) has each choice's measured noise, ringing and speed. How each step works: [DSP on DSD](DSP-on-DSD).

Defaults are in bold.
