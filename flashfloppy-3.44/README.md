# GOTEK NOTES
I have the internal version, and not the fancy one with a dial. Small screen, two buttons.

## 1040 STF
>[!NOTE]
>Twist the cable to install. Not a lot of slack.

Physical install was straightforward. I was able to mount it on the old internal drive mount points. I did cut the case a bit to make the screen easier to see.
Will probably also alter it to make the buttons easier to find as well. [TODO: GET PICS]

## 520 ST
>[!NOTE]
>The External drive has the large 19(?)-pin DIN connector.

I'm using a Floppy IDC<->DIN connector board that I found via eBay. It was originally from 5vsupply.com, but that appears to not be a thing anymore. [TODO: GET PICS]
That board also needs a 5V input and has a micro-usb port for such. I would like to modify that to NOT require it via USB, but instead from a 5V source on the motherboard,
passed through the case via a link and cable-tied to the floppy cable.

There exists another Floppy IDC<->DIN adapter [[PIC](../img/floppy_adapter2.png)], but that would interfere with the Ultrasatan Mini I have destined for the HDD port.

## GOTEK install notes
YMMV, but here's what I did to install flashfloppy on it. Mine has the ARTERY 23F415 chip, so that's why I ref at415 below. Also, I have an old mac that's my daily driver,
so I had to install dfu-utils via homebrew:

* Connect the single pin to the one next to it in order to force the Gotek into bootloader mode. Looks roughly like this:
  ```
   X <--Connect these two
  .X <-/
  ..
  ..
  ..
  ```
* Set the D0 jumper so that the machine sees this as Drive 0 (A:\), remove any other jumpers
* Connect the Gotek USB to the computer USB
* brew install dfutil
* sudo dfu-util -a 0 -s 0x08000000:unprotect:force -D dfu/flashfloppy-at415-st105-3.44.dfu
  > This might fail the first time. If so, run again
* sudo dfu-util -a 0 -D dfu/flashfloppy-at415-st105-3.44.dfu

## GOTEK/ST Disk images
You need mtools
* brew install mtools
  
### Manually creating a disk image
First, create the image
* mformat -C -f 720 -i <image>.ST ::
>[!NOTE]
>That :: is the last option for the mtools commands. Don't forget it.
Now copy files you want onto it
* MTOOLS_NO_VFAT=1 mcopy -s -i <image>.ST /path/to/files/* ::
List the files in an image
* mdir -i <image.ST> ::

### Images on the GOTEK
I put each ST image in a separate folder on the SD card that is attached to the Gotek. Do whatever you want.

Loading -000- and resetting the machine *should* get you into the FlashFloppy firmware, where you setup which ST images are mapped to which slot number.
Once you Save and Reboot, you can then use the two buttons to select the slot which then presents that disk as in the floppy drive. If you need that
disk to be in there at boot, set the number, and reset the machine. It'll then be there as the boot disk. If, for example, you already have a disk in there,
and need the next one in the set, just select the index of where you put the next disk when necessary and press whatever to get it to then read it, as if you 
physically switched disks.
