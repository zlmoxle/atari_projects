# These are all the files I needed for upgrading to TOS 1.04.

The Atari 520 ST I have is a pretty early model, motherboard C070243 rev A.

It initally only had 2 ROM chips, the early TOS that requires you to load the OS
from a floppy. This is difficult since I don't have the TOS floppies nor an external floppy drive.
I now have a Gotek and adapter cable/board, but still don't have the TOS floppies.
Even if I did, though, This machine only has 512kB of RAM, so loading the OS would
eat the most precious resource around.

SO, the goal with this is to replace the original 2-chip ROM config with a 4-chip
ROM setup using [ONEROMs](https://onerom.org) instead of buying a 6-chip set.

## The ROMs
[tos104us.img](tos104us.img) 
> The inital ROM image I found.
#

Using the ROM splitter at https://retrofixer.it/en/atari-tos-splitter/ , CRC-fixed and split it up for EPROM burning:
* [tos104us_fixed.LO](tos104us_fixed.LO)
* [tos104us_fixed.HI](tos104us_fixed.HI)
> These were my initial attempt. Split the orignal in two, thinking I could used one in LO slot, and one in HI.\
>  But if I remember my attempt, the ONEROM when emulating a 1024 chip in these 28 pin ONEROMs doesn't\
>  have enough address pins(?) [CITATION NEEDED] I'll try to rebuild it in the ONEROM studio if I can and pull that data again
#

* [tos104us_fixed.LO0](tos104us_fixed.LO0)
* [tos104us_fixed.LO1](tos104us_fixed.LO1)
* [tos104us_fixed.LO2](tos104us_fixed.LO2)
* [tos104us_fixed.HI0](tos104us_fixed.HI0)
* [tos104us_fixed.HI1](tos104us_fixed.HI1)
* [tos104us_fixed.HI2](tos104us_fixed.HI2)
> This is the fixed image, split into 6 parts for 27C128 chips/emulation
#

## ONEROM setup
The ONEROM I have (fire 28c) can't support emulating 3x 27C128 chips. So, I'm attempting to use 2 chips
to emulate 3 for LO and HI.

| File | Desc |
| --- | --- |
| [tos104_lo.01.json](tos104_lo.01.json) | Use this in ONEROM Studio to create the firmware image for the ONEROM in LO0 slot. Connect lead from X1 pin to the /CE (pin 20) of LO1 slot. |
| [tos104_lo.2.json](tos104_lo.2.json) | Use this in ONEROM Studio to create the firmware image for the ONEROM in LO2 slot. |
| [tos104_hi.01.json](tos104_hi.2.json) | Use this in ONEROM Studio to create the firmware image for the ONEROM in HI0 slot. Connect lead from X1 pin to the /CE (pin 20) of the HI1 slot. |
| [tos104_hi.2.json](tos104_hi.2.json) | Use this in ONEROM Studio to create the firmware image for the ONEROM in HI2 slot. |

Steps I used, for my unreliable memory:
1. Use the ONEROM Studio with the json files to build a firmware for each card. Save that firmware.
2. Use the [ONEROM web][https://onerom.org/web/], Local firmware image. Program each ONEROM with the appropriate firmware file.

For my 520ST, the ROM layout looks like this:
```
  HI2 <--this one is offset to the right a bit. Furthest toward the back of machine
HI1 <- removed, pin 20 connects to X1 on HI0
HI0
LO2
LO1 <- removed, pin 20 connects to X1 on LO0
LO0 <- don't install the header/jumper pins, as there's not enough clearance with the keyboard
```
>[!NOTE]
>Don't leave the USB connected when you boot. The ONEROM won't be fully booted/working. Ask me how I know.
