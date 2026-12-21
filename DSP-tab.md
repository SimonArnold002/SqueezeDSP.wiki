![The DSP tab](images/tab-dsp.png)

The settings that act on the level and the stereo picture. Sliders and numbers wait for the tab's **Save**; switches save at once.

| Control | Range | What it does |
|---|---|---|
| **Preamp (dB)** | −30 to 0 | Lowers the level before the rest of the DSP. The engine already lowers it by the EQ's and room correction's largest boost; lower the preamp only if **Clipping** at the top of the page shows red |
| **Replay Gain** | on / off | Applies ReplayGain in the engine, at 64-bit precision. **Turn off LMS's own ReplayGain** for the player (**Settings → Player → Audio → Volume adjustment**) before turning this on, or the gain is applied twice |
| Mode | Smart · Track only · Album only | As LMS's own modes. **Smart**: album gain when the track plays in album order beside the next or previous track, else track gain. **Track only**: always track gain. **Album only**: always album gain, else track gain when the album has none |
| Fixed fallback gain (dB) | −20 to 0 | The gain for a track with no ReplayGain tags (default −6) |
| Spotify Gain (dB) | −20 to 0 | The gain for Spotify tracks, which carry no tags. The default −4 dB brings Spotify (−14 LUFS) level with a ReplayGain library (−18 LUFS) |
| **Delay (ms)** | −20 to +20 | Delays one channel. Left of centre delays the left channel, right of centre the right. 0.1 ms is about 3.4 cm of distance. Double-click to recentre |
| **Balance** | −12 to +12 | Left of centre lowers the right channel, right of centre the left. Double-click to recentre |
| **Width** | −12 to +12 | Left of centre narrows the stereo image, right of centre widens it. Double-click to recentre |
| **Loudness** | on / off | Lifts bass and treble at lower volumes, as the ear hears less of both when it is quiet |
| Listening Level | 50 to 85 | The level you listen at, in dB SPL at 1 kHz. Measure it if you can; 70 is a reasonable start |

The ReplayGain and Loudness options only show while their switch is on.

The clipping dots at the top of the page expect a lower level with ReplayGain on: green from −8 to −3 dB, orange from −3 dB to full scale. With it off: green from −5 to −1 dB, orange up to full scale. Red is anything over full scale, with ReplayGain on or off: those samples were clipped, even at *+0.0 dBFS* (over by less than 0.05 dB). DSD out is red only where the level had to be held back.
