On most of the devices (with the RS-90 as an exception), the firmware is stored on and sd-card inside the device.
These sd-cards can be taken out and reflashed, which makes the devices un-brickable and the firmware easily accessible.

On the sd-card, there is a basic layout of the data:

![sd-layout](https://github.com/JackD83/Ingenic_JZ47xx/raw/master/wiki/images/sd-layout.png)

This is a little simplified but contains all necessary information

The first 8mb are unique to each revision of each device. The later partitions an data are to a degree interchangeable.


* Bootload 
[U-Boot](https://www.denx.de/wiki/U-Boot) is used as bootloader. We don't have any sources for that, but it works just fine. This also contains the boot image

* Kernel
Most of the devices use an older Linux kernel (2.6.31.3). The sources for that are available for some users of the community, but not publicly available. A custom made kernel is not required for most of the custom firmwares, but a lot of bugs reside in the kernel and can only be fixed there. The first custom kernels for some devices are already available

* Partition Table
The partition table describes the layout of the partitions on the rest of the sd-card. 





# Existing Custom Firmware to new Device Revision
To port an existing custom firmware to a new device revision, you need the original firmware. 
* extract the partition table for the custom firmware (Offset 0x01BE (dez 446), 64byte long)
* extract the first 8mb of the original firmware
* inject the partition table into those 8mb at the same offset
* inject the 8mb at the start of the custom firmware image

The image should now be ready to be put on a sd-card and put into the device
