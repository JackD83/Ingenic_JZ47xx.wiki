On most of the devices (with the RS-90 as an exception), the firmware is stored on and sd-card inside the device.
These sd-cards can be taken out and reflashed, which makes the devices un-brickable and the firmware easily accessible.

On the sd-card, there is a basic layout of the data:

![sd-layout](https://github.com/JackD83/Ingenic_JZ47xx/raw/master/wiki/images/sd-layout.png)

This is a little simplified but contains all necessary information

The first 8mb are unique to each revision of each device. The later partitions an data are to a degree interchangeable.


* Bootload 
[U-Boot](https://www.denx.de/wiki/U-Boot) is used as bootloader. We don't have any sources for that, but it works just fine. 