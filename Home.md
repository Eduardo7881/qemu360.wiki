# Welcome to the qemu360 wiki!

## What is qemu360?
QEMU360 is a Xbox 360/PPC Emulator for running:
- .xex
- .iso games
- games with title updates
etc...


QEMU360 as the name says, it's a fork of QEMU with modifications to include such a hard and nostalgic gaming console emulation.

## How far i want to get with this?
Boot at least, DASHBOARD. (yes the one whos too hard)
                          (so we technically need to load CB and HV)

## What's the Xbox 360's Boot Order?
The Xbox 360 needs some stages to boot completely into the HV mode.
- `1BL (ROM)` → `2BL (CB)` → `3BL (CD)` → `4BL (CE/CF)` → `System (being the Dashboard or an Game)`
(instead, i prefer instead: 1BL -> CB -> HV -> DASHBOARD)

## How it works?
Basically, QEMU360 depends on a bit of the code from Xenia like CRYPTO.
And all of the other code are implemented by me.

## Accuracy
Not estimated yet

## Development Status
Still in Development, expected release 1.0.0 at 2026 March.

## Contribuiting
Contributes are heavly supported and apreciated for this ambicious project!
Feel free to do any changes in the folder `hw/xbox360` and `include/hw/xbox360` (these folders contains the machine)