Welcome to the U-Boot wiki!
Please follow the steps to build.

Step1:

cd $UBOOT_TOPDIR

make a600_defconfig

make CROSS_COMPILE=aarch64-linux-gnu-

![](https://github.com/FaradayA600Platform/A600/blob/main/uboot-1.png?raw=true)

Step2 : Setup terminal:

Port : Depend on user’s env.

other setting : as below

![](https://github.com/FaradayA600Platform/A600/blob/main/uboot-4.png?raw=true)

Step3 : Load Image by ARM-compatible ICE

For communication between the host computer and the target system uses ARM-compatible ICE, such as CodeViser from J&D Tech. Users need a USB cable to connect the USB port connector on the ARM-compatible ICE to the USB port on the host PC.

Users should prepare the bin file, “u-boot.bin”, and follow the steps below:

Turn on the EVB

Execute CVD (Debugger tool provided by J&D) and press the “start debugging” button to enter the ICE debug mode Please check the pin-mux and switch on EVB if it fails to enter the ICE debug mode.

Run script file A600_LPDDR4_Cfg_4266Mbps_20211115(w_training_2fsp).cmm

![](https://github.com/FaradayA600Platform/A600/blob/main/uboot-3.png?raw=true)


