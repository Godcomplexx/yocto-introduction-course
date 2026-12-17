# U-Boot on Raspberry Pi 4 Model B

- I used a shallow clone of U-Boot `v2026.07` (`ece349ade297`). This saved download time and disk space. A full clone would let me trace changes across older releases.
- I ran `make O=build rpi_arm64_defconfig` and built U-Boot with Bootlin GCC 13.3.0, `ARCH=arm64` and `CROSS_COMPILE=aarch64-linux-`. This configuration uses the device tree passed by the firmware.
- I collected `u-boot.bin` and `bcm2711-rpi-4-b.dtb`. The DTB name identifies the SoC and board model. The Pi 2 Model B uses `bcm2836-rpi-2-b.dtb`.
- I prepared `start4.elf` and `fixup4.dat` from Raspberry Pi firmware commit `65b6a5a78b5b`. The Pi 4 uses its own GPU firmware pair and loads the early bootloader from EEPROM, so it skips `bootcode.bin`.
- I configured the firmware to load `u-boot.bin` in 64-bit mode, enabled UART and added `overlays/disable-bt.dtbo` to make UART0 available on GPIO 14 and 15.
- I formatted the SD card with an MBR partition table and one FAT32 partition labelled `UBOOT`. After copying the files, I ran `diff -qr` on the prepared boot directory and the mounted partition. All six files matched.

## Board test

I captured the UART output at 115200 baud in [serial.log](serial.log). The board reported `RPI 4 Model B` and 3.9 GiB of RAM. The boot banner matched my binary exactly, including the build timestamp `U-Boot 2026.07 (Dec 16 2026 - 20:50:29 +0400)`.

The first boot was interrupted during Ethernet negotiation. On the second boot, I let the autoboot countdown expire. The SD card contained only the files needed to start U-Boot. After the EFI boot attempt failed and four Ethernet attempts timed out, the serial console reached the `U-Boot>` prompt.

At the prompt, `version` confirmed U-Boot 2026.07 and GCC 13.3.0. The `mmc list` command identified the SD card as device 1, which explains why checks on `mmc 0` failed. I used `fatls mmc 1:1` to verify that U-Boot could read the boot files, then checked the partition layout with `part list mmc 1`.
