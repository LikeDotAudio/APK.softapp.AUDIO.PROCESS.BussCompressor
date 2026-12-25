# Buss Compressor — user manual

## Purpose
It compresses the master bus. Every channel sums into that bus. There is one unit, on the master bus.

This repository holds the tile and a notice page. The effect itself is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Use the APK.audio portal. The page takes its colors from the portal.
- Lower your monitor level before you change an effect.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

There are three ways to open the effect:
- Click the tile. It opens the desk window (route `#/busscompressor`).
- Click the desktop icon `Buss Compressor`. It opens the faceplate alone.
- Open `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/buss` for the whole Sampler with the faceplate.

## How to operate
CAUTION: A large level or gain value can make loud sound. Start at a low monitor level.

1. Open the tile `Buss Compressor` on the Launch Pad.
2. Set `RATIO`.
3. Turn `THRESHOLD` down until the meter shows reduction.
4. Set `ATTACK` and `RELEASE`.
5. Turn `MAKE-UP` to restore the level.
6. Click `IN` to compare with the dry mix.

## The screen
The faceplate, from the Mixer page (`OS/Mixer/index.html?fx=buss`):

![Buss Compressor faceplate drawn by the Sampler](../%F0%9F%93%B8Shots/AUDIO.PROCESS.BussCompressor-faceplate.png)

- A meter shows the gain reduction (`GR`) in decibels.
- Knobs: `THRESHOLD`, `SC FILTER`, `MAKE-UP`, `ATTACK`, `RELEASE`, `RATIO`, `TRIM`, `RATE-S`.
- Buttons: `IN`, `ANALOG`, `FADE OFF`.
- Side chain buttons: `F/B FEED-BACK`, `LOW THD`, `Σ S/C SUM`.
- A list `Load a setting` recalls factory settings.

The notice page of this repository, which a browser shows if you open the folder:

![Notice page of AUDIO.PROCESS.BussCompressor](../%F0%9F%93%B8Shots/AUDIO.PROCESS.BussCompressor-pointer-page.png)

The notice page has a link to the Sampler and a `?` button. Press `F1` to read the inputs, outputs and controls.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| A line says "native fallback chain" and some buttons are grey | The audio worklet did not load | Use a secure or local address and reload |
| The notice page has no colors | You opened the file from disk | Open it through the portal |
| The tile opens a notice and not the effect | The `route` key is missing or wrong | Set `route` to `#/busscompressor` in `display.json` |

## Limits
- This repository has no audio engine. It cannot process sound alone.
- The effect settings stay in the browser. Another browser does not see them.
