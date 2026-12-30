# Ender-5 Pro firmware (Marlin 2.1.3)

Marlin 2.1.3 for a Creality Ender-5 Pro with the Melzi board (ATmega1284P), the stock CR-10 style screen and a BLTouch. Based on Marlin's `Creality/Ender-5/CrealityV1` example.

> **Not yet tested on a printer.** `firmware/ender5pro-marlin-2.1.3.hex` was built with Marlin's usual avr-gcc 7.3 and uses 129,208 of 130,048 bytes, which assumes a 1 KB Optiboot bootloader. Back up the firmware already on the board and check its bootloader before flashing.

## Settings

| Setting | Value |
|---|---|
| Build volume | 220 x 220 x 300 mm |
| Homing | X and Y to maximum, Z with the BLTouch at the bed centre |
| Probe offset | X -44, Y -9, Z -3.10 |
| Leveling | Bilinear, 3 x 3, restored after `G28` |
| Steps per mm | X 80, Y 80, Z 400, E 93 |
| Bed PID | P 87.34, I 17.20, D 295.73 |
| Baby steps | 0.01 mm per click, combined with the probe Z offset (`M851`) |

These values are for one specific printer. Check them against yours, especially the probe offset and the Z steps.

Removed to fit the 128 KB chip: boot logo, custom status image, info menu, speaker, long filename scrolling, PID menus, arc support (G2/G3), extended capabilities report, host prompts and SD card writing.

## Build

```
pio run
```

The default environment is `melzi_optiboot_optimized`. The result is `.pio/build/melzi_optiboot_optimized/firmware.hex`.

## First start after flashing

The settings format changed since 2.1.2.8, so stored settings are reset:

1. `M502`, then `M500`
2. Check the values with `M503`
3. `G28` with a hand on the power switch
4. `G29`, then `M500`

## Licence

GPL-3.0, like [Marlin](https://github.com/MarlinFirmware/Marlin). The original readme is in [README-Marlin.md](README-Marlin.md).
