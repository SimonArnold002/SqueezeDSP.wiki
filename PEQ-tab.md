![The PEQ tab](images/tab-peq.png)

A parametric equaliser: as many bands as you like, each a filter of its own, with a live response graph.

## The graph

Above the bands: the response of **All Bands** together, of **Loudness** (when it is on, on the [DSP tab](DSP-tab)), and of **Everything** combined. Touch or click a band to draw it on its own as well.

## Bands

To add a band, choose its type beside **PEQ Bands** and press **Add**. Each band has its type (change it at any time), its values, and **Remove**.

| Type | What it does | Values |
|---|---|---|
| **Peak** | Raises or lowers the level around one frequency | Frequency, Gain, Q |
| **Low Shelf** | Raises or lowers everything below a frequency | Frequency, Gain, Slope |
| **High Shelf** | Raises or lowers everything above a frequency | Frequency, Gain, Slope |
| **Low Pass** | Lets through what is below the frequency, cuts what is above | Frequency, Q |
| **High Pass** | Lets through what is above the frequency, cuts what is below | Frequency, Q |

| Value | Range | Meaning |
|---|---|---|
| **Frequency** | 20 Hz to 20 kHz | Where the band acts |
| **Gain** | −25 to +15 dB | How much it raises or lowers (double-click to reset to 0) |
| **Q** | 0.1 to 20 | How wide the band is: below 1 is wide, high values are narrow (a notch) |
| **Slope** | 0.05 to 1.2 | A shelf's steepness between the normal level and the shelf level: 0.3 is gentle, 1.0 steep |

Each value has a slider and a number box; both wait for the tab's **Save**. The engine lowers the level by the largest boost itself, so the **Preamp** stays at 0 unless **Clipping** at the top of the page shows red.

## Import Filters

Drop a file on the box, or use **Choose REW or WAV File**:

- **A filter text file** (`.txt`) from **Room EQ Wizard**, **AutoEQ** or **Equalizer APO**: the page shows its contents and asks before loading. Its bands replace the player's and **Preamp** goes to 0 (waiting for **Save**); nothing else changes. The file's own preamp line is not used: the engine already lowers the level by the largest boost.
- **An FIR WAV file** (`.wav`): imported into the server's impulse folder, after which you can choose it on the [Convolution tab](Convolution-tab).

## Headphone EQ

Type at least two letters of your headphones' name. The list comes from the **AutoEQ** project ([jaakkopasanen/AutoEq](https://github.com/jaakkopasanen/AutoEq) on GitHub; the browser fetches it, so it needs internet access). Choosing a model downloads its 48 kHz FIR WAV correction, imports it to the server, and selects it for this player on the [Convolution tab](Convolution-tab). Not every model has one: then the page says *No filter found*.
