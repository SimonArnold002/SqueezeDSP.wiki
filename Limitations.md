What SqueezeDSP cannot do, or has not been tested doing.

## Server and setup

- **Needs LMS 8.1 or later; tested on 9.1 and 9.2.** 8.1 to 9.0 are untested. "Now playing" shows the rate SqueezeDSP sends only on 9.2.
- **One SqueezeDSP at a time.** The fork and Fox's original are the same plugin to LMS: installing one replaces the other. Do not accept a "SqueezeDSP" update from LMS's own plugin list, which would bring back Fox's version ([Installation](Installation)).
- **"Prefer native format" must be off** in LMS's File Types settings, or many tracks bypass the DSP. The page shows a red bar while it is on.
- **Engines not yet tested on their own hardware:** Windows x64, Linux ARM and ARM64 (Raspberry Pi). Linux x86-64 and macOS are tested.
- **Saving restarts the playing track** from where it was, so the change is heard at once. A track that cannot seek restarts from the beginning: APE (Monkey's Audio), MPEG-4 SLS, Musepack and MOV files, and streams that cannot seek, such as Radio Paradise's interactive streams. If such a track is paused, saving stops it, and Play starts it from the beginning.

## Players

- **24-bit FLAC is needed.** SliMP3 and the first Squeezebox cannot take it, so SqueezeDSP stays off for them.
- **Squeezebox 2/3 (Classic), Boom, Receiver and Transporter** have a fixed format list in LMS, which SqueezeDSP cannot change: WMA and Ogg Vorbis files play natively on them, without the DSP.
- **Upsampling needs the player to report its highest sample rate.** One that does not cannot be upsampled.
- **WAV output needs a player that reads a WAV header** (squeezelite started with `-W`). Others get FLAC.
- **DSD out** (DSD to DSD, or converting to DSD) **is only for players that play DSD natively**, sent as a DSF stream.
- **Bitrate Limiting** set for a player in LMS, or a player that asks for a smaller stream, gets MP3, Opus or Ogg Vorbis through the DSP, with no upsampling and no DSD out.

## Rates and formats

- **FLAC output goes up to 384 kHz**, WAV output up to 768 kHz.
- **A WAV stream cannot pass 4 GB:** at 352.8/384 kHz that is about 31 minutes of music; at 705.6/768 kHz about 15 (see [PCM tab](PCM-tab)).
- **DSD files:** DSF is fully supported. DFF and WavPack DSD files are untested. A DST-compressed DFF is decoded by ffmpeg rather than SqueezeDSP's own decoder. With **DSD to DSD**, a DFF file plays as PCM.
- **48 kHz-family DSD files** (DSD at 3.072 MHz and its multiples, which are rare) are refused by the decoder: they do not play while SqueezeDSP is on for the player.
- **Native DSD processing needs a fast computer** (a fast multi-core desktop Intel processor or an Apple Silicon Mac). On a slower one choose the DSP rate DXD or 176.4 kHz.
- **Native needs a DSD rate out at or above the file's.** A DSD256 file converted to DSD64 has its DSP at 352.8 kHz instead ([When Native isn't used](DSP-on-DSD#when-native-isnt-used)).

## Speed

Everything SqueezeDSP does happens in real time on the server. **Processing speed** on the Signal tab must stay above 1×; if it falls below, the music drops out. The heavy settings are: a high converter rate (352.8 kHz and up), a long upsampling filter, a long FIR filter, DSD out at DSD256 and DSD512, and the DSP rate Native. See [Troubleshooting](Troubleshooting#dropouts).
