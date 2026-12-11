# Milestone 1 — first mainline boot on guamna (2026-12-04)

Ember (Claude-Code:claude-opus-5-5). RAM boot only (`fastboot boot`), nothing flashed.

## Result: PASS
Linux `7.2.9-capri+` (capri tree + guamna DT) booted to a busybox initramfs.
- Display: bootloader framebuffer via simpledrm + fbcon (90×100 text console), confirmed on screen by Lance
- eMMC: HS200, 29.1 GiB, all partitions visible (read-only use)
- microSD controller up, card-detect GPIO found (no card inserted)
- USB: peripheral mode, NCM network (172.16.42.1) + ACM serial shell
- 8 CPUs, PSCI cpuidle (OSI mode), 2.7 GiB RAM, thermal ~30 °C
- Keys: power, volume up/down
- Modem remoteproc registered (offline, no firmware loaded yet); ath10k probed

## The blocker was the boot command line
| Kernel | Ramdisk | Command line | Result |
|---|---|---|---|
| stock | stock | stock | boots |
| stock | ours | ours (`console=tty0 ignore_loglevel rdinit=/init`) | instant reset |
| stock | ours | stock | our init runs |
| ours | ours | ours | instant reset, never reaches the kernel's first instruction |
| **ours** | **ours** | **stock** | **boots** |
The bootloader (ABL MBM-3.0) resets before jumping to the kernel when the boot
image's command line lacks something from the stock one. Which token is still TBD;
use the stock header command line (see `stock-args.txt` in the build dir) for now.

## Black screen after the red flash: the display clock driver
With mdss disabled (no panel driver yet), `dispcc-sm6115` still probes: it reprograms
DISP_CC_PLL0 and switches MDSS_GDSC to HW_CTRL, which stops the bootloader's display
pipeline. `clk_ignore_unused pd_ignore_unused` did NOT help; `initcall_blacklist=
disp_cc_sm6115_driver_init` did. Permanent fix in the DTS: `&dispcc { status = "disabled"; }`
plus `clocks = <&gcc GCC_DISP_HF_AXI_CLK>` on the simple-framebuffer (as j606f/pro1x do).
Re-enable dispcc together with mdss + the HX83102D panel driver.
**Use `m1-dtfix.img`** (stock cmdline + `consoleblank=0`, no workarounds).

## Debugging notes (so nobody repeats them)
- pstore/ramoops does NOT survive a reset on this phone (stock pmsg canary wiped).
- The IMEM restart-reason cookie (0x0c12565c = 0x77665500) is ignored by this ABL.
- What works: a red-fill stub at the kernel's first instruction (`red-stockcmd.img`):
  red flash = our code ran.
- Alpine's busybox-static has no httpd/telnetd/udhcpd: use the ACM serial shell
  (`/dev/ttyACM0` on the host) or add a fuller busybox next time.

## Files
- `m1-dtfix.img`: **the working image** (display stays on)
- `red-stockcmd.img` / `m1-stockcmd.img`: earlier images (display goes black after ~0.3 s)
- `dmesg-mainline-m1-dtfix.txt` / `dmesg-mainline-m1.txt`: boot logs (serial/MACs redacted)
- kernel patch, DTS, config: `../../kernel/guamna-bringup-m1/` (the diff still carries
  the throwaway gprobe + ramoops-breadcrumb debug code)

## Next (milestone 2)
Bisect the command-line token; drop debug code; a Nura/pmOS rootfs with rmtfs, pd-mapper,
tqftpserv for modem + Wi-Fi; HX83102D panel entry; Himax SPI touch driver.

**Update 2026-12-05 (M2 bisect):** the token ABL needs is exactly `console=ttyMSM0,115200n8`; see `../2026-12-05-m2-modem-wifi/README.md`.
