A600 bootloader code is stored in the SPI flash.
We provide two kinds of flash layouts: One is Secureboot and the other is normalboot. 
The User can follow below sequence to program images to SPI Flash via UBoot.

SecureBoot
 1.  Plug SPI Flash in the U35 socket of A600 EVB.

 2.  Stop at UBoot console then download SecureBootImage.bin (BL2) and fip.bin (ATF) to 0x81000000 and 0x82000000 sequentially, via ICE or TFTP.

 3. In uboot console, run these commands to program image.
# sf probe
# sf erase 0x0 0x100000
# sf write 0x81000000 0x0 0x7000        ; program SecureBootImage.bin
# sf write 0x82000000 0x10000 0xE0000   ; program fip.bin



NormalBoot

1. Plug SPI Flash in the U35 socket of A600 EVB.

2. Stop at UBoot console then download u-boot.bin to 0x82000000 sequentially thru TFTP.

3.  In uboot console, run these commands to program image.

#sf probe
#sf erase 0x80000 0x60000
#sf write 0x82000000 0x80000 0x60000   ; program u-boot.bin