# Motorola Moto G86 5G (nice) — Kernel Manifest

Manifest repository for building the Linux kernel for the **Motorola Moto G86 5G (`nice`)**, based on the Android 17 platform.

## Manifest Information

| Property | Details |
| --- | --- |
| Device | Motorola Moto G86 5G |
| Codename | `nice` |
| Android Version | 17 |
| Release Tag | `MMI-A171VNH.50-16` |

## Device Specifications

| Item | Specifications |
| --- | --- |
| Chipset | MediaTek Dimensity 7300 (`mt6878`) |
| CPU | 4x Cortex-A78 2.5 GHz + 4x Cortex-A55 2.0 GHz |
| GPU | Arm Mali-G615 MC2 |
| RAM | 8 / 12 GB |
| Storage | 256 / 512 GB |
| Shipped Android Version | 15 |
| Display | 6.67-inch pOLED, 2712 x 1220 |
| Battery | 5200 mAh Li-Po (non-removable) |

## Building

To start building the kernel, run the following command in your terminal:

```bash
repo init -u https://android.googlesource.com/kernel/manifest.git -b common-android14-6.1-lts --depth=1
```

Then add the `local_manifest`:

```bash
git clone https://github.com/matheusxda/android_kernel_motorola_nice_manifest.git -b MMI-A171VNH.50-16 .repo/local_manifest
```

Sync:

```bash
repo sync -c -j4
```

To build the kernel image:

```bash
DEFCONFIG_OVERLAYS=ext_config/moto-mgk_64_k61-nice.config MODE=user ./kernel_device_modules-6.1/build.sh
```

## Disclaimer

This project is provided for development and educational purposes.

**Use at your own risk.**

Building or flashing a modified Android kernel can result in boot loops, crashes, data loss, device soft-bricks, or other unexpected behavior.

## Credits

Thanks to everyone that contributed to the project:

| Project | Author / Maintainer |
| --- | --- |
| [Moto G86 Android 15 Kernel Manifest](https://github.com/dx0101x/motorola_nice_manifest) | [@dx0101x](https://github.com/dx0101x) |
