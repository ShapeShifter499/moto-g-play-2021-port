# guamna (stock DT) vs capri (mainline DTS) — 2026-12-04

Ember (Claude-Code:claude-opus-5-5). Sources: live `/sys/firmware/fdt` from the phone (stock 4.19 vendor DT, LineageOS 24.0 on RZA31.Q2-146-14-22-2 firmware) vs `sm4250-motorola-capri.dts` @ `michaelmcallister/linux-motorola-capri` `232c314e89` (Linux 7.2.9). Driver checks against our 7.3.0-rc6 tree.

## Verdict
capri is a very good base. SoC, PMICs, memory map, touch wiring and speaker amp family match; **the panel and the touch controller differ**, and touch is the one real driver gap.

## Same as capri (carry over)
| Area | guamna stock | capri mainline |
|---|---|---|
| SoC id | `qcom,msm-id = <0x1a1 0x10000>` (SM4250) | same |
| Board id | `<0x200 0xb200>` | `<0 0xb200>` |
| PMICs | PM6125 + PMI632 (+ PM8008 camera PMIC) | PM6125 + PMI632 |
| Firmware carve-outs | cdsp 0x51a00000/8M, adsp 0x52200000/0x1c00000, ipa 0x53e00000 + 0x53e10000, gpu 0x53e15000 | identical |
| Debug regions | ramoops 0xaf000000, motorola-debug 0xaef9d800.. | identical |
| Touch wiring | SPI `qupv3_se2` @ 0x4a88000 (= mainline `spi2`), IRQ GPIO 67, reset GPIO 66 | identical |
| Resolution | 720 × 1600 | 720 × 1600 |
| Speaker amp | Awinic aw882xx @ i2c-1 0x34 | aw882xx (capri-specific binding) |
| Wi-Fi/BT | `qcom,icnss` (WCN3950-class) | wcn3950 |
| eMMC | sdhc_1 @ 0x4744000 | same |
| Charger/FG | PMI632 smb5 + qg | PMI632 typec/vbus; battery via capri-battery.dtsi |

## Different (work needed)
| Area | guamna | capri | Mainline status (7.3) |
|---|---|---|---|
| **Panel** | `mipi_mot_vid_hlt_720p_652`: **Himax HX83102D**, HLT, video mode, DCS backlight (max 0xccc), reset seq `1/5ms 0/2ms 1/60ms`, 68×151 mm | DJN NT36525B | `panel-himax-hx83102.c` exists → add a guamna/HLT entry; init + timings from the stock DT (`qcom,mdss-dsi-on-command`), e.g. with linux-mdss-dsi-panel-driver-generator |
| **Touch** | **Himax HX83102D TDDI over SPI**, fw `hlt_Himax_firmware.bin` (131072 B, saved) | Novatek NT36525B SPI (out-of-tree in capri's kernel) | **No SPI Himax driver** in 7.3 (only I2C `himax_hx83112b`, `himax_hx852x`) → biggest gap |
| Panel variants | stock firmware carries touch fw for **Himax (HLT), Ilitek (HLT, TM) and Novatek** → guamna shipped with several panel/touch combos; this unit = HLT Himax | one tested panel | port must document/detect the variant |
| microSD | sdhc_2 @ 0x4784000, card-detect GPIO 88 | not enabled | standard sdhci-msm; just enable |
| Headset switch | FSA4480 @ i2c-1 0x42 | — | `fsa4480` driver exists |
| Extra parts | TPS61280 boost @ i2c-1 0x75, ABOV SAR sensor @ i2c-2 0x20 (capsense ×3) | — | not needed for bring-up |
| RAM | 3 GB (2.8 GB visible) | 4 GB variant | none |

## Unknowns (need a fresh-boot dmesg = one reboot, Lance's OK)
- exact aw882xx chip id (decides aw88261 vs aw88081/aw88166/aw88399 driver)
- panel/touch probe order and regulator usage at boot

## Suggested first milestone
`fastboot boot` (RAM only, nothing flashed) a capri-derived DTS with: simple-framebuffer (bootloader-initialised panel), USB gadget networking, eMMC, SD, Wi-Fi. Then the HX83102D panel entry, then the Himax SPI touch driver.

## Update 2026-12-04 (after one normal reboot, Lance-approved): speaker amp identified
- Fresh-boot log: `re/stock-RZA31.Q2-146-14-22-2-lineage24/dmesg-fresh-boot-20261204.txt` (vendor driver v0.1.17 prints only "aw882xx detected").
- **Chip ID register 0x00 = `0x1852`** (read from the vendor driver's sysfs `reg` dump). 0x1852 is a family ID shared by AW88263 / AW88264(A) / AW88298 (Awinic datasheets); the exact part isn't distinguishable by ID.
- Stock node: `awinic,aw882xx_smartpa` @ i2c-1 0x34, reset GPIO 97, IRQ GPIO 102, AFE RX port 0x1000 / TX 0x1001.
- **Same as capri:** amp @ i2c-1 0x34, reset GPIO 97, same `aw882xx_spk_reg.bin` register file → capri's `motorola,capri-aw882xx` speaker path (working, gain capped −18 dB) should carry over almost as-is.
- Mainline 7.3 has **no** driver for 0x1852: aw88261 (0x2113) explicitly rejects it; aw88395 0x2049, aw88166 0x2066, aw88081 0x2116, aw88083 0x2407. Out-of-tree prior art: sm6350-mainline's AW88264 driver for the Fairphone 4 (same 0x1852 ID).
- Touch extras from the same boot: Himax HX83102 probe, `build_id=0x1203`, `config_id=0x0002`.
