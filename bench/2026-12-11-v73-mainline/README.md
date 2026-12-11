# v7.3 on torvalds/linux, and the dtb-section test (2026-12-11)

RAM boots only (`fastboot boot`); nothing flashed.

Kernel: [linux-moto-g-play-2021-guamna](https://github.com/ShapeShifter499/linux-moto-g-play-2021-guamna)
`guamna/v7.3` = torvalds `v7.3` + Michael McAllister's bootloader layer (2 commits,
cherry-picked) + the guamna DTS. Userspace: the M2 Alpine initramfs.

## Result: PASS (config-m2 + ARM64_MOTOROLA_CAPRI_BOOT)
```
 0.67 init, kernel 7.3.0-guamna+
 4.28 usb0 up (NCM + ACM)
 8.51 modem remoteproc running
12.55 wlan0 present, MAC from the bootloader
18.89 wifi scan: 65 BSS
18.95 modem: MPSS.HA.1.0.c7-00011-KAMORTA_GEN_PACK-1.434452.4.519979.7
mmc1: new UHS-I speed SDR104 SDXC card ... 183 GiB   (microSD, card detect GPIO 88)
```
The Nura kernel config (lg-joan's config + guamna's SoC options, KASLR and 52-bit VA on)
also reaches userspace (USB gadget up in about 3 s).

## The dtb section
See [docs/BOOTLOADER.md](../../docs/BOOTLOADER.md), rule 2. `mkshim.py` is the generator
for the self-made shim DT that was tried (and refused); kept for the record.
