![The Convolution tab](images/tab-conv.png)

Convolution applies an **FIR filter** (an impulse response, a WAV file) to the music: room correction made with a measurement tool such as Room EQ Wizard, a headphone correction, or any filter you have made.

| Control | What it does |
|---|---|
| **Load FIR File** | Choose the impulse file for this player, or **None**. The filter applies as soon as one is chosen |
| **FIR Strength** | 0 to 100%: blends the filtered and the unfiltered sound. At 0% the convolver is bypassed |

## Impulse files

- **WAV**, **mono** (the same filter on both channels) or **stereo** (one per channel).
- **Any sample rate.** SqueezeDSP resamples the filter to the rate it plays at, and keeps its level the same at every rate. A file at 44.1 kHz (CD rate) is a good choice.
- **Where they live:** the `SqueezeDSP/Impulses` folder in LMS's preferences folder (**Settings → Information** shows where that is). Copy files there, or import them from the [PEQ tab](PEQ-tab)'s **Import Filters** box, or let **Headphone EQ** fetch one.

SqueezeDSP lowers the level by the filter's own peak gain, so a correction that boosts somewhere cannot clip on its own. Combined with EQ boosts, keep an eye on the **Clipping** row in the signal path.

A long filter at a high rate is the heaviest work SqueezeDSP does: check **Processing speed** in the signal path stays above 1× after choosing one, especially with the converter at 352.8 kHz and above.
