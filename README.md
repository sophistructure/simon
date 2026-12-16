# Corne ZMK config

Firmware for a Corne with nice!nano v2 controllers and nice!view screens.

- **ZMK:** `main` (Zephyr 4.1), pinned to a specific commit
- **Screens:** [nice!view gem](https://github.com/M165437/nice-view-gem)
- **Keymap editing:** [ZMK Studio](https://zmk.studio) over USB on the left half, or edit `config/corne.keymap`

## Flashing

1. Push to GitHub; the **Actions** tab builds the firmware.
2. Download the zip from the finished run.
3. Double-tap reset on a half, then copy its `.uf2` onto the `NICENANO` drive:
   `corne_left…` to the left half, `corne_right…` to the right.

If the halves won't pair, flash `settings_reset…` to both, then reflash the normal files.
