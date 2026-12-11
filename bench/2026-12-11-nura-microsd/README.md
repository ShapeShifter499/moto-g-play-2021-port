# Nura on the microSD card (2026-12-11)

Result: **PASS.** Nura (postmarketOS) phosh is installed on a 200 GB microSD card and
RAM-boots with `fastboot boot`. The eMMC (LineageOS) and every phone partition are
untouched. A full power cycle (Nura → fastboot → RAM boot → the same install) is proven.

| Part | What |
|---|---|
| Kernel | `linux-motorola-guamna` 7.3.0-r0 = [`guamna/v7.3`](https://github.com/ShapeShifter499/linux-moto-g-play-2021-guamna/tree/guamna/v7.3) `fe34a5a10249` |
| pmaports | [`device-motorola-guamna`](https://github.com/ShapeShifter499/pmaports-motorola-guamna/tree/device-motorola-guamna), Nura base `2b1a0813a6`, the same base as the LG V30 |
| UI | phosh 0.59 (phoc + the phrog greeter) |
| Initramfs | `postmarketos-initramfs` 3.12.9-r1 (carries the ext4 resize fix, see below) |
| Boot tool | [`guamna-boot`](https://github.com/ShapeShifter499/moto-g-play-2021-guamna-pmos-packages) |

## What works

- systemd boots to `running` with 0 failed units, root on the SD (`mmcblk1p2`, 177 GiB
  after the resize).
- The modem remoteproc runs. msm-firmware-loader reads the firmware from the phone's own
  partitions (read-only); rmtfs and tqftpserv are active.
- Wi-Fi: NetworkManager scans (56 networks).
- USB networking (NCM gadget `1d6b:0104`), with SSH as `user` at 172.16.42.1.
- phoc and the phrog greeter run on `simpledrm`, which is the bootloader's framebuffer.
- Persistence: a marker file written before a reboot is still there after the next RAM
  boot.

## Not yet

- **Touch** (Himax SPI) and the **panel driver** (Himax HX83102D). The greeter is drawn on
  the bootloader framebuffer but can't be unlocked on the device. Use SSH.
- **Mobile data.** ModemManager finds the modem but reports "Failed to find a net port":
  mainline has no IPA support for SM6115/SM4250 yet.
- **GPU** (Adreno 610; freedreno and turnip support it once the display path is up),
  audio, battery, Bluetooth.
- **The clock** starts two days behind: nothing sets the time without network, and the RTC
  isn't used yet.

## Install (once)

The SD card is written from LineageOS (userdebug, `adb root`) on the phone itself, so no
card reader is needed. On the build host:

```sh
pmbootstrap -c ~/.config/pmbootstrap_guamna.cfg init      # device motorola-guamna, ui phosh
pmbootstrap -c ~/.config/pmbootstrap_guamna.cfg install --sector-size 512
I=<work>/chroot_native/home/pmos/rootfs/motorola-guamna.img
adb root
adb exec-in "dd of=/dev/block/mmcblk1 bs=4194304; sync" < $I     # mmcblk1 = the microSD
adb shell "head -c $(stat -c %s $I) /dev/block/mmcblk1 | md5sum"   # must match md5sum $I
```

`mmcblk1` is the microSD and `mmcblk0` is the eMMC. Check the card's size and name in
`/sys/block/mmcblk1/` before writing. The write took 986 s, and the readback md5 matched.

## Boot (every time)

```sh
guamna-boot extract-dtb               # once, in LineageOS: saves the phone's own dtb section
guamna-boot boot boot.img             # first boot: the install's boot.img
```

After the first boot, boot the image the install keeps up to date, so a kernel or
initramfs upgrade on the phone carries over:

```sh
ssh user@172.16.42.1 sudo systemctl reboot --reboot-argument=bootloader
scp user@172.16.42.1:/boot/boot.img boot-sd.img     # before the reboot
guamna-boot boot boot-sd.img
```

If the phone ends up in LineageOS instead (for example after a power-off),
`guamna-boot boot` takes it to fastboot with `adb reboot bootloader` first.

Measured power cycle: `reboot` → fastboot after about 20 s; `fastboot boot` 12 s; USB
gadget 10 s later; SSH 32 s after that.

The host side of the USB link has no address by default:
`sudo ip addr add 172.16.42.2/24 dev <the new enp…u… interface>`.

## Two things that went wrong, both fixed

1. **The root filesystem was not grown.** Nura's initramfs grew the partition, but
   `resize2fs` refused and the failure was silent, leaving a 2.4 GB root. The pmaports fork
   carries the LG V30 port's fix (`e2fsck -f -p`, then resize again) as
   `postmarketos-initramfs` 3.12.9-r1. On the first boot the root was grown online with
   `resize2fs /dev/mmcblk1p2`.
2. **Two command-line traps.** `systemctl reboot bootloader` fails on current systemd with
   "Too many arguments"; use `--reboot-argument=bootloader`. Also, `guamna-boot repack`
   lost its output when given a relative path; fixed in the packages repo (`5e070b2`).

Logs are kept locally: the kernel command line carries the serial number, MAC addresses and
partition UUIDs.

Signed-off-by: Lance <Gero3977@gmail.com>
Assisted-by: Claude-Code:claude-opus-5-5
