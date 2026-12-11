# Provenance and credits

- **Moto G10 (capri) port** — Michael McAllister,
  [michaelmcallister/linux-motorola-capri](https://github.com/michaelmcallister/linux-motorola-capri)
  (branch `capri-7.2`). The guamna kernel carries his bootloader compatibility layer
  (`arch/arm64/kernel/capri-*`, `scripts/capri/`) as his commits, cherry-picked with
  authorship kept, and the guamna DTS is derived from his `sm4250-motorola-capri.dts`.
  `kernel/reference/capri-michaelmcallister-capri-7.2/` is an unmodified copy of his files
  at `232c314e89`, for comparison.
- **PM6125 RPM regulators** — from `sm4250-oneplus-billie2.dts` by Iskren Chernev (mainline).
- **SM6115/SM4250 SoC support** — mainline Linux (Linaro and community contributors).
- **Nura / postmarketOS** — pmaports, boot-deploy, msm-firmware-loader.
- guamna hardware facts were read from the phone's own device tree and logs (kept locally,
  as they contain the serial and MAC addresses).

Bring-up: Lance, with Claude Code (Anthropic) as assistant; commits carry
`Signed-off-by: Lance` and `Assisted-by: Claude-Code:<model>`.
