# Changelog

## December 2026

- The NPU device tree is now the default. A kernel install writes `/boot/npu.txt` (and fetches the NPU driver) unless `/boot/nonpu.txt` exists. u-boot still trials every NPU boot and falls back to the normal device tree (`npuoff.txt`) if the box doesn't confirm.
- `joyhome-npu disable` now writes `/boot/nonpu.txt`, so kernel updates don't turn the NPU back on; `joyhome-npu enable` removes it.
- Boxes need the new `zz-joyhome-boot` and `joyhome-npu` from `box/`; `boot.cmd`/`boot.scr` are unchanged.
