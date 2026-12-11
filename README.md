# Motorola Moto G Play 2021 (guamna) — mainline Linux

Mainline Linux and [Nura](https://nura.eco) (postmarketOS) on the Motorola Moto G Play 2021
(`guamna`, XT2093, Qualcomm SM4250 "bengal"). This repo holds the bring-up notes, bench
evidence and test harness. Everything is RAM-booted with `fastboot boot`: nothing is
flashed to the phone, and Nura runs from a microSD card.

| Repo | What |
|---|---|
| **moto-g-play-2021-port** (this) | docs, bench evidence, bring-up history |
| [linux-moto-g-play-2021-guamna](https://github.com/ShapeShifter499/linux-moto-g-play-2021-guamna) | kernel: torvalds/linux + guamna, branch `guamna/v7.3` |
| [pmaports-motorola-guamna](https://github.com/ShapeShifter499/pmaports-motorola-guamna) | Nura pmaports fork, branch `device-motorola-guamna` (`device-motorola-guamna`, `linux-motorola-guamna`) |
| [moto-g-play-2021-guamna-pmos-packages](https://github.com/ShapeShifter499/moto-g-play-2021-guamna-pmos-packages) | extra packages and host tools (`guamna-boot`) |

The same layout as the LG V30 port ([lg-v30-port](https://github.com/ShapeShifter499/lg-v30-port)).
Both devices track the same mainline release (v7.3) and the same Nura pmaports base.

## Status

| Milestone | Date | Result |
|---|---|---|
| M1 first mainline boot | 2026-12-04 | bootloader framebuffer console, eMMC, USB shell |
| M2 modem + Wi-Fi | 2026-12-05 | modem remoteproc + QMI (45 QRTR services), Wi-Fi scan, from a RAM-booted Alpine initramfs |
| v7.3 on torvalds/linux | 2026-12-11 | plain v7.3 + the bootloader layer: modem, Wi-Fi and microSD (SDR104) work |
| [Nura on microSD](bench/2026-12-11-nura-microsd/) | 2026-12-11 | phosh install on the SD, RAM-booted; modem, Wi-Fi, USB SSH; full power cycle proven |
| [M3 panel + GPU](bench/2026-12-11-nura-microsd/#m3-panel-backlight-and-gpu) | 2026-12-11 | real DSI panel (Holitech HTF065H045 / Himax HX83102D), backlight control and blanking, Adreno 610 on freedreno |

Not yet: touch (Himax SPI; the lockscreen shows but can't be unlocked on the device, so use
SSH), mobile data (no IPA for SM6115 in mainline), audio, battery, Bluetooth.

## The two bootloader rules

Motorola's bootloader (ABL, MBM-3.0) is strict. Details in [docs/BOOTLOADER.md](docs/BOOTLOADER.md).

1. The boot.img command line must contain the exact token `console=ttyMSM0,115200n8`,
   or the phone resets before the kernel runs.
2. The boot.img dtb section must hold the phone's own SoC DTBs; it refuses a mainline DTB.
   The kernel therefore carries the mainline DTB itself and swaps it in at early boot
   (Michael McAllister's Moto G10 layer). `guamna-boot` repacks a Nura boot.img with
   the phone's own DTB section before RAM-booting it.

## Firmware

No Motorola or Qualcomm firmware is in any of these repos. On Nura, msm-firmware-loader
mounts the phone's own firmware partitions read-only at boot; rmtfs keeps the modem's
EFS writes in RAM.

## Layout

| Path | What |
|---|---|
| `docs/` | bootloader rules, stock-vs-capri comparison |
| `bench/<date>-<milestone>/` | each milestone's README, init scripts and redacted logs (boot images are kept locally; `SHA256SUMS` lists them) |
| `kernel/` | bring-up diffs and configs per milestone, and the capri reference files |

Logs are redacted: the bootloader prints the serial number and MAC addresses on the
kernel command line.

Credits: see [PROVENANCE.md](PROVENANCE.md).
