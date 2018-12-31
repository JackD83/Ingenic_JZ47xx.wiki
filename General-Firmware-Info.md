# SD-Card layout 
On most of the devices (with the RS-90 as an exception), the firmware is stored on and sd-card inside the device.
These sd-cards can be taken out and re-flashed, which makes the devices un-brickable and the firmware easily accessible.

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

## Partitions
The partition layout varies from firmware to firmware. They can be freely chosen by the author of the firmware. In general, the fist partition is formatted ext3 and contains the **rootFS**, the root file system. 
Most rootfs are created using [buildroot](https://buildroot.org/). It contains a linux system with the tools compiled for a specific hardware. As all the JZ47xx devices are very similar, the rootfs can be shared between the different devices.

The second partition is most likely a swap partition to extend the limited ram with slow memory on the sdcard. 

The last partition is fat32 formatted. Fat32 is necessary to allow windows Pcs to read and write the data over usb and in a card reader. This partition contains all the emulators and apps. While those programs should run on all devices while using the same rootfs, differences in the kernel and different hardware (screen resolution, buttons) make certain adjustments necessary. 



# Existing Custom Firmware to new Device Revision
To port an existing custom firmware to a new device revision, you need the original firmware. 
* extract the partition table for the custom firmware (Offset 0x01BE (dez 446), 64byte long)
* extract the first 8mb of the original firmware
* inject the partition table into those 8mb at the same offset
* inject the 8mb at the start of the custom firmware image

The image should now be ready to be put on a sd-card and put into the device
