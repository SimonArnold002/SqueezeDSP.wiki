## The page shows a red bar at the top

LMS's **Prefer native format** is on, so many tracks go to the player without the DSP. Press **Turn it off** on the bar.

## The Signal tab shows no rows while a track plays

Check, in order:

1. **DSP is on** for this player (top of the page).
2. **The player takes 24-bit FLAC.** If not, the page says so under the DSP switch, and SqueezeDSP stays off for it.
3. **The format.** On a Squeezebox Classic, Boom, Receiver or Transporter, WMA and Ogg Vorbis files play without the DSP ([Limitations](Limitations#players)).
4. **No other plugin is changing the player's transcoding** (C-3PO, for example). Disable it for this player.
5. **Restart LMS.** SqueezeDSP writes its rules when LMS starts and when a player connects.

**A quick listening check:** on the PEQ tab add a **High Pass** band at 2000 Hz and a **Low Pass** band at 4000 Hz and save. If the music sounds like an old transistor radio, the DSP is working. Remove both bands afterwards.

## Dropouts

Look at **Processing speed** on the Signal tab. Below 1× the server cannot keep up. If it says *Buffering* instead, the server is waiting for the stream itself (a slow network or streaming service), not for SqueezeDSP. Lighten the load, one step at a time:

- On the [SRC tab](SRC-tab), set a lower **Max rate**, or turn the converter **Off**.
- Choose a **Short** upsampling filter.
- On the [DSD tab](DSD-tab), choose the DSP rate **176.4 kHz** instead of DXD or Native, and a lower **DSD rate** on the SRC tab.
- Use a shorter FIR filter on the [Convolution tab](Convolution-tab).
- Use **PCM (WAV 24-bit)** output if your player takes it: it saves the FLAC encoding.

**Stages** on the [Debug tab](Debug-tab) shows which part uses the most.

If the speed is well above 1× and you still hear dropouts, the cause is more likely the network or the player.

## Clipping

**Clipping** at the top of the page shows red dots: the output went past full scale. The engine already lowers the level by your EQ's largest boost, so lower the **Preamp** on the [DSP tab](DSP-tab) a little at a time until the dots stay green or orange.

## It sounds quieter than before

Expected when EQ, room correction or ReplayGain are in use: SqueezeDSP lowers the level to leave room for boosts. DSD also plays 6 dB below PCM unless you set the DSD tab's **Gain** to +6 dB.

## A UPnP or bridged player stops at the end of a track

Turn on **Exact length** on the [Debug tab](Debug-tab).

## Logs

- **The engine's log**, `squeezedsp.log`, is in LMS's log folder (**Settings → Information** shows where). Each line names the player.
- **In a browser:** `http://<your-server>:9000/squeezedsp/log` shows its last 300 lines, read-only. Add `?player=Living%20Room` (a player's name or id) for one player's lines, `lines=1000` for more (up to 5000), or `match=` to keep only lines holding a word: for example `/squeezedsp/log?player=Living%20Room&lines=1000`.
- **Debug** (on the [Debug tab](Debug-tab)) adds the engine's detailed lines for every player from the next track. Turn it off again afterwards.
- SqueezeDSP's own messages (setup, errors) are in LMS's **server log**: search it for `SqueezeDSP`.

When asking for help, say which version you run (**Settings → Manage Plugins** shows it), the player, what is playing, and what the Signal tab shows.
