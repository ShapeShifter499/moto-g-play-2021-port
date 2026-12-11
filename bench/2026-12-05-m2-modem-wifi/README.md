# Milestone 2 — modem + Wi-Fi on mainline, clean kernel, cmdline rule (2026-12-05)

Ember (Claude-Code:claude-opus-5-5). RAM boots only (`fastboot boot`), nothing flashed.
Storage is only read: the modem firmware partition is mounted `ro,noload`, and rmtfs runs
with `-r` (EFS partitions opened O_RDONLY, modem writes kept in a RAM shadow buffer).

## Result: PASS — `m2-final.img`
Boot to a ready system in ~19 s, no manual steps (status lines from `init`, final image):
```
 0.71 init starts (kernel 7.2.9-capri+, no debug code)
 4.33 usb0 172.16.42.1 up (NCM + ACM serial, telnetd on usb0 only, udhcpd)
 7.48 firmware copied from modem_b (180 files) into /lib/firmware (RAM)
 8.59 modem remoteproc running (rmtfs -r -P -s starts it)
12.62 wlan0 present, MAC from the bootloader's wifimacaddr
18.97 wifi scan: 56 BSS (2.4 + 5 GHz; ath10k loaded the guamna board file)
19.01 modem answers QMI over QRTR: MPSS.HA.1.0.c7-00011-KAMORTA_GEN_PACK-1.434452.4.519979.7
19.04 45 QRTR services published (WDS, NAS, UIM, Voice, WMS, LOC, IMS, ath10k WLFW ...)
```
SIM: none in the phone (`qmicli --uim-get-card-status` → absent). Wi-Fi was scanned, not
connected (no network credentials on the bench). 2.5 GiB RAM free.

## The bootloader command-line rule (bisected)
| Test | Command line | Result |
|---|---|---|
| T0 | `consoleblank=0` | reset → LineageOS |
| T1 | stock tokens 1–5 (androidboot.console/hardware/memcg, console, earlycon) | boots |
| T2 | `console=ttyMSM0,115200n8 consoleblank=0` | **boots** |
| T3 | `console=tty0 consoleblank=0` | reset |
| T4 | `console=ttyMSM0,115200n8 console=tty0 consoleblank=0` | boots |
| T5 | `console=ttyMSM0 consoleblank=0` | reset |

**The Moto ABL needs the exact token `console=ttyMSM0,115200n8`.** Without it, it resets before
the kernel's first instruction. It then rewrites *every* `console=` value to `console=null`
(seen in /proc/cmdline in T4), and prepends `rcupdate.rcu_expedited=1 rcu_nocbs=0-7 kpti=off`
and appends `quiet` plus its own androidboot.* / wifimacaddr / slot tokens. So `console=tty0`
cannot be used to get kernel messages on screen; init writes to /dev/tty0 directly instead.
Other arguments can be appended freely.

## What changed since M1
- Kernel: gprobe/IMEM probe + pstore breadcrumb writer removed; the diff is now only the
  guamna compatible in capri-fdt.c, the two capri scripts, the DTS and its Makefile line
  (`kernel/guamna-bringup-m2/guamna-m2-clean.diff`).
- Config: `QCOM_PD_MAPPER=y` (in-kernel pd-mapper has sm4250 tables, so no userspace
  pd-mapper), `VFAT_FS`, NLS 437/iso8859-1/utf8.
- DTS: `qcom,calibration-variant = "Motorola_Guamna"` on &wifi (for a future board-2.bin).
  Today ath10k falls back to `board.bin` = the phone's own `bdwlan_guamna_ipa.bin` (what
  stock's cnss-daemon loads, per the stock dmesg). ath10k reports qmi board_id 0xff,
  chip_id 0x120.
- Userland: Alpine edge aarch64 (`alpine-packages.txt`) — busybox(+extras), rmtfs 1.3,
  tqftpserv 1.3, qrtr 1.2, qmi-utils, wpa_supplicant, iw, wireless-regdb. Installed with
  apk.static `--usermode --no-scripts`; ath10k `firmware-5.bin` from Arch linux-firmware
  20261124. **No Motorola firmware is inside the image**: it is read from the phone's own
  modem partition at boot.

## Gotchas found this milestone
- **guamna's modem partition is ext4, not vfat** (capri's is vfat). Mount `-t ext4 -o ro,noload`.
- **init can beat the eMMC partition scan** (init 0.78 s, partitions 0.80 s): wait for
  `PARTNAME=modem$slot` before building /dev/disk/by-partlabel (no udev).
- The remoteproc is named `modem` in sysfs (not its node name).
- tqftpserv misses `modem_pr/mcfg/...mbn_*.dig` and `/readwrite/datablock`, `mcfg.tmp`: harmless
  for Wi-Fi/QMI; MCFG (carrier config) will matter for real cellular use.
- `dmesg` on this kernel prints the full bootloader cmdline, which carries the **serial and
  MACs**. Logs here are redacted (checked: 0 hits); raw logs stay in /build only.

## Files
`m2-final.img` (boot image, cmdline T2), `initramfs-m2.cpio.gz`, `init`,
`cmdline-bisect-results.tsv`, `alpine-packages.txt`, `logs/` (redacted dmesg, daemon logs,
QRTR service list for run 1 = manual recovery, run 2 = clean, final image status),
`SHA256SUMS`. Build dir: skyforge `/build/ember-guamna-20261204/` (`m2/`).

## Next (milestone 3)
HX83102D panel entry (+ re-enable dispcc/mdss), Himax SPI touch, then a persistent rootfs
(microSD) with ModemManager/NetworkManager, MCFG, audio (aw88264-class amp), GPU.
