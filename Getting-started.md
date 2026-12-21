## Open the page

- **Material:** open a player's menu (in **Manage players**, the player's settings, or the player list in the main menu) and choose **SqueezeDSP**. It is not there while Material's settings are password-locked.
- **Material's Extras**, the **Settings** link in **Manage Plugins**, or the **Plugins** link in LMS's Default and Classic skins also open it.
- **Any browser:** `http://<your-server>:9000/squeezedsp`

Every way in opens the same page. Inside Material it fills Material's dialog; see [The page](The-page) for how it looks on a desktop and on a phone.

## First steps

1. **Choose the player.** Inside Material it is the one named in the dialog's title: tap the title to switch. Opened on its own, use the page's **Player** list.
2. **Turn DSP Engine on.** A new player starts with it **off**, so it plays exactly as it would without SqueezeDSP.
3. **Play something.** The **Signal** tab fills in: the track, each stage it goes through and how fast SqueezeDSP is running. If a track plays and it shows no rows, see [Troubleshooting](Troubleshooting#the-signal-tab-shows-no-rows-while-a-track-plays).
4. **Set the sound** on the tabs: [DSP](DSP-tab), [PEQ](PEQ-tab), [Convolution](Convolution-tab), [Crossfeed](Crossfeed-tab). To change rate or format, use [SRC](SRC-tab), [PCM](PCM-tab) and [DSD](DSD-tab).
5. **Save.** A switch or a choice button saves at once. A slider or a number waits for its tab's red **Save** (see [The page](The-page#saving)).

**A quick check that the DSP is working:** on the PEQ tab add a **High Pass** band at 2000 Hz and a **Low Pass** band at 4000 Hz and save. The music should sound like an old transistor radio. Remove both bands afterwards.

