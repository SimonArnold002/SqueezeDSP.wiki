## Requirements

- **Lyrion Music Server 8.1 or later.** Tested on 9.1 and 9.2; 8.1 to 9.0 should work but are untested. Older versions cannot fill in the track details SqueezeDSP's rules need, so tracks would not play. On 9.2, "now playing" also shows the rate SqueezeDSP sends the player.
- **A server SqueezeDSP has an engine for:** Linux x86-64, macOS (Apple Silicon and Intel), Windows x64, Linux ARM and ARM64 (Raspberry Pi). The Windows and Linux ARM engines are built but not yet tested on their own hardware.
- **A player that takes 24-bit FLAC.** That is every current player (squeezelite, piCorePlayer, Squeezebox Touch, Radio, Boom, Classic, Transporter and the bridges). SliMP3 and the first Squeezebox cannot, so SqueezeDSP stays off for them.

## Install

1. In LMS: **Settings → Manage Plugins**.
2. At the foot of the page, under **Additional repositories**, add:
   `https://raw.githubusercontent.com/SimonArnold002/SqueezeDSP/main/repo.xml`
3. Press **Apply**. **Squeeze DSP (Gipsy SRC Version)** appears in the list. Tick it and press **Apply** again.
4. Restart LMS when it asks.

The plugin is large (it carries its engine for every platform), so the download takes a few seconds.

### If you already have Fox's SqueezeDSP

The fork is the same plugin as Fox's original (the same name inside LMS), so you have one or the other, never both. LMS offers whichever has the higher version number; the fork's are above Fox's current release, so LMS offers the fork as an update. Your saved settings and impulse files are kept.

> **Do not accept a "SqueezeDSP" update from LMS's own plugin list.** If Fox publishes a version numbered above the fork's, LMS will offer it as an update and it would replace the fork. If your LMS installs plugin updates automatically, turn that off.

## One LMS setting

SqueezeDSP needs LMS's **Prefer native format (decoding on the player) whenever possible** to be **off** (**Settings → Advanced → File Types**). With it on, a FLAC file goes to the player untouched and the DSP never sees it.

You do not have to find it: while it is on, the SqueezeDSP page shows a red bar at the top with a **Turn it off** button.

![The Prefer native format bar](images/prefer-native-bar.png)

## Next

[Getting started](Getting-started)
