**English** · [Polski](README.md)

# EP-2350 Ting · Config Studio

**[Open the web editor](https://maciejjankowski.com/fun-and-games/instruments/ting/)**

Edit your EP-2350 Ting’s `config.json` in a browser. Build an effects chain, assign modulation and watch the JSON preview update as you turn the knobs. Each bank holds four presets.

![Tape Trail in Config Studio with Delay knobs and a live JSON preview](docs/editor-en.png)

## Get started

1. [Download the project ZIP](https://github.com/maciejjankowski/te-ep-ting-2350/archive/refs/heads/main.zip), extract it and open `index.html` in your browser. No installation is required. The editor needs an internet connection to load React and Babel from a CDN.
2. Click **English** in the toolbar, or open `index.html?lang=en` to start in English. Switching languages preserves your edits.
3. Choose **Night Shift**, **Dub & TV Gangster** or **Factory ROM**. To open your own configuration, click **Import JSON**.
4. Select a slot and drag a knob up or down. Hold **Shift** for fine adjustments or use the arrow keys. Double-click to restore the effect’s default value for that parameter.
5. Review the validation messages and click **Download config.json**. Save your changes before switching banks, as loading another bank replaces all four presets.

Click an effect below the DSP chain to append a block. Drag its six-dot handle to reorder it, or focus the handle with Tab and press ↑ or ↓. Modulation assignments follow the block.

## Official Teenage Engineering resources

- [EP-2350 Ting product page](https://teenage.engineering/store/ep-2350-ting)
- [Sound packs and installation instructions](https://teenage.engineering/downloads/ep-2350/sound-packs)
- FX presets (ZIP) · [Radio](https://teenage.engineering/_img/6932f5aee678a840cb2a2510_original.zip) · [Mysterious](https://teenage.engineering/_img/6932f5dbb498744324998672_original.zip) · [Dub](https://teenage.engineering/_img/6932f608854b3640cbcd556c_original.zip)

## Night Shift

[Download the four presets as JSON](presets/night-shift.json). They use the built-in samples. Try **Tape Trail** first and move the handle to control how long the echoes repeat.

| Slot | Preset | Sound | Handle controls |
| --- | --- | --- | --- |
| 1 | Tape Trail | Dark echoes with cross-channel feedback | Delay feedback |
| 2 | Sub Room | An octave down, blended with the original signal and a short reverb | Reverb time |
| 3 | AM Radio | Narrow-band distortion reminiscent of a transistor radio | Distortion mix |
| 4 | Tin Moon | Metallic frequency shifting with a long spring reverb tail | Frequency shift |

## Before transferring to your Ting

The editor checks for duplicate effects with single-instance limits, invalid modulation rows and the total estimated sample size. Copy any custom WAV files separately and keep a backup of your original `config.json`.

This unofficial editor has no audio preview. The Night Shift presets have not been tested on hardware.
