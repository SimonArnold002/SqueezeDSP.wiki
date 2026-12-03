## Open the page

- **Material:** open a player's menu (in **Manage players**, the player's settings, or the player list in the main menu) and choose **Squeeze DSP (Gipsy SRC Version)**. It is not there while Material's settings are password-locked.
- **Material's Extras**, the **Settings** link in **Manage Plugins**, or the classic skin's menu also open it.
- **Any browser:** `http://<your-server>:9000/squeezedsp`

Every way in opens the same page, in the interface you last chose (below).

## Two interfaces

SqueezeDSP has two interfaces with the same settings:

- **Classic interface:** a standard Material version.
- **New interface:** SqueezeDSP's own web version.

A new install opens the classic one. Use **New interface** at its top right to switch; the new page has **Classic interface** in the same place to switch back. The choice is for the whole server, and either one can be used from Material on a phone.

This wiki shows the new interface. The classic interface has the same tabs and controls under the same names.

## First steps

1. **Choose the player** in the row of names under the title. A greyed name is a player that is not connected.
2. **Turn DSP on.** A new player starts with DSP **off**, so it plays exactly as it would without SqueezeDSP.
3. **Play something.** The **Signal path** fills in: the track, each stage it goes through and how fast SqueezeDSP is running. If it says *SqueezeDSP is not in this player's signal path*, see [Troubleshooting](Troubleshooting).
4. **Set the sound** on the tabs: [DSP](DSP-tab), [PEQ](PEQ-tab), [Convolution](Convolution-tab), [Crossfeed](Crossfeed-tab). To change rate or format, use [SRC](SRC-tab), [PCM](PCM-tab) and [DSD](DSD-tab).
5. **Save.** A switch or a choice button saves at once. A slider or a number waits for its tab's red **Save** (see [The page](The-page#saving)).

**A quick check that the DSP is working:** on the PEQ tab add a **High Pass** band at 2000 Hz and a **Low Pass** band at 4000 Hz and save. The music should sound like an old transistor radio. Remove both bands afterwards.

![The page on a phone](images/phone.png)
