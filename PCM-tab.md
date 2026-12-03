![The PCM tab](images/tab-pcm.png)

**Output** is what a PCM stream goes out to the player as, after the DSP:

| Output | For |
|---|---|
| **FLAC 24-bit** | Every player (the default). Up to 384 kHz |
| **PCM (WAV 24-bit)** | A player that reads a WAV header: squeezelite started with `-W`. Up to 768 kHz. The server skips the FLAC encoding stage |

A player that cannot read a WAV header is shown *PCM needs a player that reads a WAV header (squeezelite started with -W). This player gets FLAC.*

**WAV's size limit:** a WAV stream cannot pass 4 GB, so it does not suit tracks longer than about 15 min at 705.6/768 kHz, 31 min at 352.8/384 kHz, 62 min at 176.4/192 kHz, 2 h at 88.2/96 kHz or 4 h at 44.1/48 kHz. FLAC has no such limit.

PCM tracks are resampled by the filters on the [SRC tab](SRC-tab).

## Smaller streams

Two cases override the output:

- **LMS's Bitrate Limiting** set for the player (**Settings → Player → Audio**): it gets MP3 at that bitrate, through the DSP (*Bitrate Limiting is set for this player in LMS, so it gets MP3 at … kbps*).
- **A player that asks for a smaller stream** gets MP3 (320 kbps), Opus (256 kbps) or Ogg Vorbis (quality 10), whichever it takes, through the DSP.

Neither is upsampled, and DSD in them plays as PCM.
