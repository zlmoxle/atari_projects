These are all the files I needed for upgrading to TOS 1.04.

tos104us.img 
  -The inital ROM image I found.

Using the ROM splitter at https://retrofixer.it/en/atari-tos-splitter/ , CRC-fixed and split it up for EPROM burning:
tos104us_fixed.LO
tos104us_fixed.HI
  ^These were my initial attempt. Split in two thinking I could used one in LO slot, and one in HI.
  But if I remember my attempt, the ONEROM when emulating a 1024b chip in these 28 pin chips doesn't
  have enough address pins(?) [CITATION NEEDED] I'll try to rebuild it in the ONEROM studio if I can
  and pull that data again

tos104us_fixed.LO0
tos104us_fixed.LO1
tos104us_fixed.LO2
tos104us_fixed.HI0
tos104us_fixed.HI1
tos104us_fixed.HI2
  ^This is the fixed image, split into 6 parts for 27C128 chips/emulation

The ONEROM i have (file 28c) can't support 3 27C128 chips. So, I'm attempting to use 2 chips
to emulate 3 for LO and HI.

tos104_lo.01.json
  ^Use this in ONEROM Studio to create the firmware image for the ONEROM in LO0 slot.
  ^connect lead from X1 pin to the /CE (pin 20) of LO1 slot.
tos104_lo.2.json
  ^Use this in ONEROM Studio to create the firmware image for the ONEROM in LO2 slot.
tos104_hi.01.json
  ^Use this in ONEROM Studio to create the firmware image for the ONEROM in HI0 slot.
  ^connect lead from X1 pint to the /CE (pin 20) of the HI1 slot.
tos104_hi.2.json
  ^Use this in ONEROM Studio to create the firmware image for the ONEROM in HI2 slot.
