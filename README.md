# NeuroMod

A modulation multi-effect (VST3): six modulation modules in one window, each with its own switch and three knobs. Free, non-commercial, part of the Neuro plugin family.

![NeuroMod](NeuroMod-screenshot.png)

## Modules

The signal runs through the modules in order (1 to 6 by default). **Drag a module card by its header onto another one to swap them.** The order is saved with your preset. Only Chorus is on by default.

| # | Module | What it does | Knobs |
|---|---|---|---|
| 1 | **CHORUS** | three modulated delay lines plus the dry signal | Rate, Depth, Mix |
| 2 | **FLANGER** | short sweeping delay, comb filter | Rate, Depth, Feedback (±95 %) |
| 3 | **PHASER** | six all-pass stages, three notches in the spectrum | Rate, Depth, Feedback (±90 %) |
| 4 | **TREMOLO** | level modulation | Rate, Depth, Shape (sine / triangle / square) |
| 5 | **VIBRATO** | pure pitch modulation (100 % wet) | Rate, Depth, Wow (tape-like random drift) |
| 6 | **RING MOD** | ring modulator with sum and difference tones | Freq (20 Hz - 5 kHz), Shape, Blend |

Global controls: **SPREAD** (LFO offset between left and right, 0-180°; at 180° the tremolo becomes an auto-pan), **MIX**, **OUTPUT** (up to +6 dB) and **TEMPO SYNC** FREE / SYNC.

## Highlights

- **Tempo sync:** in SYNC mode the Rate knob picks the LFO cycle length, from 4 bars to 1/32, including dotted and triplet values. The LFOs lock to the host timeline and land exactly on the beat after a rewind. You can type values like `1/8` or `1/4.`.
- **Zero latency**, no oversampling. Delays use cubic (Hermite) interpolation.
- Flanger and phaser keep a steady loudness at any feedback setting.
- With all modules off, the signal passes through bit for bit.
- Modules switch on and off smoothly, without clicks.
- **Modulation view:** one lane per module showing two LFO cycles, with live moving dots for the left and right channels.
- **Frequency response view:** live response of chorus, flanger and phaser, and their sum.
- Double-click a knob to reset it, click the number to type a value, hover for tooltips. The window resizes from 75 % to 200 %.
- There are also hidden surprises when some knobs are pushed to the limit.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroMod-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroMod.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
