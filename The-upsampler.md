How SqueezeDSP's upsampler is built, and what each part does. To choose a filter, see the [SRC tab](SRC-tab) and the [filter guide](Filter-guide).

SqueezeDSP's upsampler is a **two-stage polyphase resampler**. It was written from scratch for the SqueezeDSP engine and uses no code or coefficients from SoX, soxr or any other resampler. It runs inside the engine before the DSP, so the EQ and room correction work at the high rate.

- **Stage A, the character filter:** the filter you choose by ear.
- **Stage B, the rate mover:** a gentle stage that takes the audio the rest of the way to any rate.
- **Both stages are polyphase:** they only work out the samples that are kept.

## Upsampling and polyphase

**Upsampling** makes new samples between the ones the recording already has. A CD gives 44,100 samples a second; at 705.6 kHz the upsampler supplies 15 new samples between every pair of real ones.

The new samples come from a **low-pass filter**. It works out the smooth curve through the real samples and keeps out the mirror copies of the music (images) that would otherwise appear above the original top note. How it does this shapes the treble and sharp sounds such as drum hits and plucked strings. That is why the filter is chosen by ear.

**The textbook way** is wasteful: put zeros between the real samples, filter everything, then throw away most of the results when the rate is not an exact multiple.

**The polyphase way** gives the same output for a fraction of the work:

1. The filter is cut into small sub-filters, called **phases**, ahead of time. There is one phase for each position a new sample can sit at between two real samples.
2. For each output sample, the upsampler picks the phase that matches its position.
3. It applies that phase only to the real samples around it. The zeros are never multiplied and the thrown-away samples are never worked out.

## Stage A: the character filter

Stage A is the filter you hear. It always changes the rate by exactly 2 and sits at the top edge of the lower of the two rates. Going up, that is the original recording's edge: 22.05 kHz for a CD, 48 kHz for a 96 kHz file.

You choose it with three settings.

**Shape and length**

| Filter | What it does to the sound |
|---|---|
| Kaiser · Short | Full treble to 20 kHz, eases off just above. Short ringing |
| Kaiser · Long | Keeps the whole top octave, then a steep cut. Rings longer |
| Kaiser · Extra-long | The steepest cut, closest to the edge. The longest ringing |
| Gaussian · Short | Treble eased at the very top. Short ringing |
| Gaussian · Medium | Full to 20 kHz, then a softer slope than Kaiser |
| Gaussian · Long | Keeps the whole top octave, with Gaussian shaping |
| Half-band | Keeps the whole top octave and lets a little through just above it, on purpose |
| Slow roll-off | A gentle treble fade that starts early. Very short ringing |
| Non-ringing | Never rings. The softest treble. No phase choice |

Kaiser and Gaussian remove the images completely. Half-band, Slow roll-off and Non-ringing let some through on purpose, for their sound.

**Phase.** Every filter rings briefly around a sharp sound. Phase decides where the ringing sits.

| Phase | Where the ringing sits |
|---|---|
| Linear | Equally before and after. The treble stays in step with the rest |
| Intermediate 80% | Mostly like Linear, with less before |
| Intermediate 70% | Less before again |
| Intermediate | Faint before, more after |
| Minimum | None before, all after. The treble arrives a fraction of a millisecond late |

**CD-rate or hi-res.** One filter is chosen for tracks at 48 kHz and under, another for hi-res tracks. Converting to PCM and converting to DSD each have their own pair. The defaults are **Kaiser · Short · Intermediate 80%** for CD-rate tracks and **Kaiser · Short · Linear** for hi-res.

None of the 41 filters is "best": they are choices of character. The [filter guide](Filter-guide) gives each one's figures.

## Stage B: the rate mover

Stage B takes the audio from Stage A's rate to the rate the player wants. It has no character of its own: it is always linear phase and gentle.

- **Any rate to any rate.** It works as a fraction, up by L and down by M, so the 48 kHz family reaches 705.6 kHz too (96 kHz to 705.6 kHz is ×147/20).
- **Up or down.** It handles odd steps such as 44.1 kHz to 48 kHz, and steps down.
- **It stays out of the music.** It is flat across everything Stage A passes and removes only what Stage A has already cut, so it adds no sound of its own.

**Why two stages:** one big filter doing the whole conversion costs about 174 million calculations a second per channel. The pair gives Stage A's sound for about 38 million.

## How the stages fit together

![The two stages going up, an odd step, and going down](images/upsampler-stages.svg)

- **Going up:** Stage A doubles the source rate with your filter, then Stage B takes it the rest of the way.
- **An odd step** (44.1 kHz to 48 kHz): Stage A still doubles first, to 88.2 kHz, then Stage B comes down to 48 kHz. Your filter is never skipped.
- **Going down:** Stage B comes down to twice the target, then Stage A halves it with your filter. Nothing above the new top edge folds back into the music.

Going down, Half-band, Slow roll-off and Non-ringing run as Kaiser · Short in your chosen phase. Their deliberate leakage would otherwise fold into the music.

## The supporting parts

- **64-bit floating point throughout.** A peak that falls between two samples is never clipped on the way through.
- **In time, the right length.** The filters' delay is removed at the start and played out with silence at the end. The output starts exactly where the input does, and each track comes out at exactly the right length.
- **True gapless.** At a track's end, the samples still inside the filters are handed to the next track. An album comes out bit for bit the same as one continuous file.
- **Volume changes at a join.** Where ReplayGain differs between two tracks, the last track's tail keeps its own level.
- **A rate change at a join.** Where the next track has a different source rate, the last track's tail plays out in full first, then the new track starts fresh.
- **Already at the target rate:** the track skips the upsampler (the Signal tab shows no SRC row).
- **Speed.** On Intel and AMD processors the engine works out four output samples at once (AVX2), with the same result. Designing the filter at the start of a track takes from almost nothing up to about a third of a second.

## Compared with SoX

Before SqueezeDSP had its own upsampler, upsampling ran before the engine: ffmpeg's soxr for linear phase, and LMS's own SoX for intermediate and minimum phase.

| | SoX / soxr | SqueezeDSP's upsampler |
|---|---|---|
| Filter choice | Linear only through ffmpeg; other phases needed LMS's SoX | 41 filters (9 shapes, 5 phases), chosen separately for CD-rate and hi-res tracks |
| Peaks between samples | LMS's SoX 14.4.4 clips them inside its resampler | Nothing clips on the way through |
| Gapless albums | Each track resampled alone: a 0.4–2.5 ms blip at every join | Bit for bit the same as one continuous file |
| What the server needs | An ffmpeg built with soxr (LMS does not ship ffmpeg) | Nothing extra |

On cleanliness the two are level: both remove the images by about 170 dB.

## Where it is used

- **Convert to PCM:** every rate change, in either rate family, up or down.
- **Convert to DSD:** a PCM track is upsampled to 705.6 kHz and the DSP runs there. The modulator then takes it to the DSD rate (see [DSP on DSD](DSP-on-DSD)).
- **Native DSD's Non-ringing integrator** uses the same Non-ringing shape, at the DSD rate.

DSD files on the DXD route do not use the upsampler: they go through SqueezeDSP's own DSD decoder ([DSP on DSD](DSP-on-DSD)).
