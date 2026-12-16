# U-Boot on Raspberry Pi 4 Model B

- I used a shallow clone of U-Boot `v2026.07` (`ece349ade297`). This saved download time and disk space. A full clone would let me trace changes across older releases.
- I ran `make O=build rpi_arm64_defconfig` and built U-Boot with Bootlin GCC 13.3.0, `ARCH=arm64` and `CROSS_COMPILE=aarch64-linux-`. This configuration uses the device tree passed by the firmware.
- I collected `u-boot.bin` and `bcm2711-rpi-4-b.dtb`. The DTB name identifies the SoC and board model. The Pi 2 Model B uses `bcm2836-rpi-2-b.dtb`.
- I prepared `start4.elf` and `fixup4.dat` from Raspberry Pi firmware commit `65b6a5a78b5b`. The Pi 4 uses its own GPU firmware pair and loads the early bootloader from EEPROM, so it skips `bootcode.bin`.
- I configured the firmware to load `u-boot.bin` in 64-bit mode, enabled UART and added `overlays/disable-bt.dtbo` to make UART0 available on GPIO 14 and 15.
- I formatted the SD card with an MBR partition table and one FAT32 partition labelled `UBOOT`.

## Board test

Pending. I still need to verify the boot files on the card and capture the serial log up to the `U-Boot>` prompt.
