![The Debug tab](images/tab-debug.png)

Two switches for chasing problems. Both save at once.

| Control | What it does |
|---|---|
| **Debug** | Writes the engine's detailed debug lines to `squeezedsp.log`, for every player, from the next track. Leave it off unless you are chasing a problem: the log grows quickly. See [Troubleshooting](Troubleshooting#logs) |
| **Exact length** | Sends each track's exact length at its start, for this player. This can help a UPnP or bridged player that gets stuck at the end of a track to move on. It is on by default, and greyed while DSP Engine is off; a preset or **Reset** leaves it alone |
