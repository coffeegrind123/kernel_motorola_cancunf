# kernel_motorola_cancunf

The Linux 5.10 kernel for the **moto g54 5G** (XT2343, `cancunf`, MediaTek Dimensity 7020 / MT6855), built for [cancunf-lineage24-hardened](https://github.com/coffeegrind123/cancunf-lineage24-hardened), a hardened LineageOS 24 (Android 17) build.

## What it is

- **Base:** [DragonHeart](https://github.com/cyberknight777/dragonheart_kernel_motorola_cancunf) by Cyber Knight, which carries MediaTek's and Motorola's drivers for this phone. Its full history is kept here.
- **Upstream:** merged with Google's `android12-5.10` (Android Common Kernel) at 5.10.272.
- **Hardening:** GrapheneOS's kernel hardening, backported from its 6.1 kernel where it applies to 5.10:
  - kernel stack offset randomisation
  - zeroing of freed memory
  - slab canaries
  - read-only data after boot
  - extra heap and argument-block randomisation
  - forced module signing
  - the lockdown LSM in confidentiality mode
  - and more

  Each change and how it was proven on the phone is in the ROM repo's [docs/08-kernel.md](https://github.com/coffeegrind123/cancunf-lineage24-hardened/blob/main/docs/08-kernel.md).

## Branch

`android12-5.10` is the only branch, and it is what ships. Other people's commits keep their authors.

## Building

The ROM repo builds and packages this kernel with [`build/kernel.sh`](https://github.com/coffeegrind123/cancunf-lineage24-hardened/blob/main/build/kernel.sh):
- clang `r416183b`
- defconfig `dragonheart-frozen_defconfig` (the configuration of DragonHeart's shipped build, with our hardening on top)
- every module signed

The packaged result goes to [device_motorola_cancunf-kernel](https://github.com/coffeegrind123/device_motorola_cancunf-kernel), branch `cancunf-lineage24`, which the ROM ships. With forced module signing, the kernel refuses modules signed with any other key, so a kernel built from here needs its modules from the same build.

## License

GPL-2.0, as Linux: see [COPYING](COPYING) and [LICENSES/](LICENSES). Linux's own README is [README](README).
