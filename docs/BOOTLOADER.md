# The guamna bootloader (Motorola ABL, MBM-3.0)

## Rule 1: the console token (bisected 2026-12-05)

The boot.img command line must contain `console=ttyMSM0,115200n8` exactly. Without it
the ABL resets before the kernel's first instruction (`console=ttyMSM0` alone or
`console=tty0` alone both reset). The ABL then rewrites every `console=` to
`console=null`, prepends `rcupdate.rcu_expedited=1 rcu_nocbs=0-7 kpti=off` and appends
`quiet` plus its own `androidboot.*`, Wi-Fi/Bluetooth MAC and slot tokens. Anything else
can be appended. Bisect table: `bench/2026-12-05-m2-modem-wifi/cmdline-bisect-results.tsv`.

## Rule 2: only its own DTBs (measured 2026-12-11)

The stock boot.img dtb section holds two generic SoC base DTBs (`qcom,bengal`,
`qcom,msm-id = <0x1a1 0x10000 0x1bc 0x10000>`, `qcom,board-id = <0 0>`). The ABL picks
one and applies the matching entry of the `dtbo` partition (4 overlays; guamna PVT uses
entry 2, board-id `0x200 0xb200`), which turns it into the guamna DT.

Header-v2 boot images tried, all with the same mainline v7.3 kernel:

| dtb section | Result |
|---|---|
| mainline guamna DTB, board-id `0x200 0xb200` | refused, back to fastboot |
| mainline DTB, board-id `0 0`, built with `-@` | refused |
| shim DT of our own: stock ids, `/memory`, `/chosen`, empty nodes at all 123 overlay label paths (all 4 overlays apply with `fdtoverlay`) | refused |
| the same shim + empty `aliases`, `psci`, `firmware`, `cpus`, `reserved-memory` | refused |
| one stock base DTB | **boots** |
| the stock dtb section (both DTBs) | **boots** |

So the ABL needs more than the selection ids and a cleanly applying overlay; it was not
bisected further. The kernel uses Michael McAllister's Moto G10 layer instead
(`ARM64_MOTOROLA_CAPRI_BOOT`): the mainline DTB is embedded in the kernel, and at early
boot `capri_prepare_fdt()` copies the ABL's RAM map, initramfs location, command line and
Wi-Fi MAC into it, then boots it. The ABL also loads the kernel at base + 0x80000, so the
uncompressed Image is wrapped with a 0x180000-byte prefix that branches to it
(`scripts/capri/wrap-image.py`).

For Nura, boot-deploy writes the mainline DTB into the dtb section (it requires one for
header v2), and `guamna-boot` (moto-g-play-2021-guamna-pmos-packages) swaps in the
phone's own dtb section, read from its boot partition over adb, before `fastboot boot`.
Nothing is flashed; the `dtbo` partition is untouched.

## Other bootloader facts

- `fastboot oem` has no log command (`blog` unsupported); a refused image just returns
  to fastboot after about 5 s, while a kernel that dies resets into Android.
- USB IDs: fastboot `22b8:2e80`; LineageOS `18d1:4e11`.
- pstore does not survive a reset and the IMEM restart cookie is ignored, so neither
  works as a debug channel.
