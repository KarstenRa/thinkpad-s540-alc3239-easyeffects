# ThinkPad S540 (ALC3239) EasyEffects Speaker Profile

EasyEffects output profile for reducing bass-related rattling on the integrated speakers of a Lenovo ThinkPad S5-S540.

## Target hardware

- **Notebook:** Lenovo ThinkPad S5-S540
- **Machine type / model:** 20B3 / 20B30077GE
- **Audio codec:** Realtek ALC3239 (HDA codec ID `10ec:0283`, Lenovo subsystem ID `17aa:2215`)
- **Audio controller:** Intel 8 Series HD Audio (`8086:9c20`)
- **Output:** built-in speakers

This profile was tested on Ubuntu 24.04 with Linux `7.0.0-44-generic`, PipeWire `1.0.5`, WirePlumber `0.4.17`, and EasyEffects `7.1.6`. Other ThinkPad S540 variants, codec revisions, distributions, and EasyEffects versions may behave differently.

## What it does

The processing chain in `S540-HighVolume-160.json` is:

1. **High-pass filter:** 160 Hz, `x4` slope. Reduces low-frequency energy that makes the small speakers rattle at higher playback levels.
2. **Bass enhancer:** bypassed. Harmonic bass enhancement was tested but increased rattling at louder levels.
3. **Multiband compressor:** compression is enabled for the lowest band only (threshold `-24 dB`, ratio `2.5:1`, 50 ms attack, 200 ms release). Its +2 dB output gain adds modest loudness before the limiter, while reducing bass peaks without compressing the whole signal.
4. **Limiter:** `-2 dB` threshold, 4 ms lookahead, and 2/8 ms attack/release. This limits digital peaks; it cannot protect a physically damaged speaker.

The profile targets a tinny, rattling sound from the internal speakers. Testing found that a higher high-pass cutoff and low-band compression reduced the rattle; adding synthetic bass harmonics made it worse. The trade-off is less deep bass. This is a subjective starting point, not a measured calibration or a replacement for a vendor driver.

On the tested unit, this 160 Hz profile was the best variant tried at an 84% output level, but it does not guarantee that all rattling disappears.

The profile does not repair loose parts, worn speaker surrounds, or other hardware faults. A remaining rattle at high volume may be a physical limit of the speakers.

## Activate

1. Install EasyEffects and ensure PipeWire is running.
2. Copy the profile into EasyEffects' output preset directory:

   ```sh
   mkdir -p ~/.config/easyeffects/output
   cp S540-HighVolume-160.json ~/.config/easyeffects/output/
   ```

3. Start EasyEffects, load the output preset, and make sure effects are not bypassed:

   ```sh
   gtk-launch com.github.wwmm.easyeffects
   easyeffects --load-preset S540-HighVolume-160
   easyeffects --bypass 2
   ```

   The preset should then appear in EasyEffects under **Output**.

4. To start EasyEffects automatically at login, copy the included desktop entry:

   ```sh
   mkdir -p ~/.config/autostart
   cp autostart/easyeffects.desktop ~/.config/autostart/
   ```

   EasyEffects loads its last-used output preset when it starts. Select `S540-HighVolume-160` once before logging out.

## Bypass and revert

- Temporarily bypass all EasyEffects processing: `easyeffects --bypass 1`
- Re-enable processing: `easyeffects --bypass 2`
- To try a different sound, select another output preset in EasyEffects. The profile is not a kernel driver and does not change ALSA codec initialization.

EasyEffects may also process Bluetooth output while active, depending on the selected PipeWire routing.
