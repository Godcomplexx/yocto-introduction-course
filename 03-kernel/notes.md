# Linux on Raspberry Pi 4 Model B

I used the Raspberry Pi kernel tree (`rpi-6.18.y`, [commit 33686318b4a9](https://github.com/raspberrypi/linux/commit/33686318b4a9e659296cd3f76c05c951f1f2ebb7)) for its Pi 4 configuration and device tree overlays. I ran `make bcm2711_defconfig`, then used `make menuconfig` to extend `CONFIG_LOCALVERSION` from `-v8` to `-v8-Godcomplexx`.

I built the kernel, modules and device trees with Bootlin GCC 13.3.0, `ARCH=arm64`, `CROSS_COMPILE=aarch64-linux-` and `make -j8 Image modules dtbs`. I copied the kernel and device tree files to the FAT32 boot partition and used `make modules_install INSTALL_MOD_PATH="$PWD/../rootfs"` to stage the modules for the ext4 root filesystem.

With the new device tree, U-Boot could no longer read the card at `mmc 1:1`. I checked `mmc list`, found the SD card on device 0 and loaded `Image` from `mmc 0:1`. I passed the firmware's updated device tree to Linux and selected the root partition by its PARTUUID.

The [UART log](boot.log) shows the manual boot after the automatic EFI and network attempts failed. At the BusyBox prompt, `uname -r` returned `6.18.68-v8-Godcomplexx`, matching the directory in `/lib/modules/`.
