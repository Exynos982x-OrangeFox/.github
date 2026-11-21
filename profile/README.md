<p align="center">
  <img src="banner.png" alt="Exynos982x-OrangeFox — OrangeFox Recovery builds for Samsung devices on Exynos 9820 / 9825" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Exynos982x-OrangeFox/OrangeFox_Exynos982x/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/Exynos982x-OrangeFox/OrangeFox_Exynos982x?label=latest%20release&color=f97316&style=flat-square"></a>
  <a href="https://github.com/Exynos982x-OrangeFox/OrangeFox_Exynos982x/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Exynos982x-OrangeFox/OrangeFox_Exynos982x/total?color=f97316&style=flat-square"></a>
  <img alt="Base" src="https://img.shields.io/badge/OrangeFox-R12.0%20(fox__12.1)-f97316?style=flat-square">
  <img alt="Status" src="https://img.shields.io/badge/status-stable-brightgreen?style=flat-square">
</p>

Unofficial [OrangeFox Recovery](https://orangefox.tech) for the Samsung Galaxy S10, Note10 and F62
series, built from open device trees, with **/data decryption** using the TEE of your installed
ROM — no proprietary files shipped, nothing to update when your ROM gets a new security patch.

### 📥 Get it

Builds, installation guide, requirements and known issues are all in
**[OrangeFox_Exynos982x](https://github.com/Exynos982x-OrangeFox/OrangeFox_Exynos982x)**.
Read the requirements first: these builds target ROMs built on the LineageOS device trees, not One UI.

### 📱 Devices

| Device | Codename | Device tree |
| :-- | :-- | :-- |
| Galaxy S10e | `beyond0lte` | [android_device_samsung_beyond0lte](https://github.com/Exynos982x-OrangeFox/android_device_samsung_beyond0lte) |
| Galaxy S10 | `beyond1lte` | [android_device_samsung_beyond1lte](https://github.com/Exynos982x-OrangeFox/android_device_samsung_beyond1lte) |
| Galaxy S10+ | `beyond2lte` | [android_device_samsung_beyond2lte](https://github.com/Exynos982x-OrangeFox/android_device_samsung_beyond2lte) |
| Galaxy S10 5G | `beyondx` | [android_device_samsung_beyondx](https://github.com/Exynos982x-OrangeFox/android_device_samsung_beyondx) |
| Galaxy Note10 | `d1` | [android_device_samsung_d1](https://github.com/Exynos982x-OrangeFox/android_device_samsung_d1) |
| Galaxy Note10 5G | `d1x` | [android_device_samsung_d1x](https://github.com/Exynos982x-OrangeFox/android_device_samsung_d1x) |
| Galaxy Note10+ | `d2s` | [android_device_samsung_d2s](https://github.com/Exynos982x-OrangeFox/android_device_samsung_d2s) |
| Galaxy Note10+ 5G | `d2x` | [android_device_samsung_d2x](https://github.com/Exynos982x-OrangeFox/android_device_samsung_d2x) |
| Galaxy F62 | `f62` | [android_device_samsung_f62](https://github.com/Exynos982x-OrangeFox/android_device_samsung_f62) |

Confirmed working by testers on the Galaxy S10+, Note10, Note10+ and Note10+ 5G, with LineageOS 23.2,
Evolution X, Matrixx and Project Infinity-X ([details](https://github.com/Exynos982x-OrangeFox/OrangeFox_Exynos982x#tested-roms)).

All devices share the [common tree](https://github.com/Exynos982x-OrangeFox/android_device_samsung_exynos9820-common).
Each device tree's README explains how to build it.

### 💬 Feedback

Tried it on a device or ROM that is not listed yet? File a
[test report](https://github.com/Exynos982x-OrangeFox/OrangeFox_Exynos982x/issues/new?template=test_report.yml) —
even if everything works. Found a bug? Open a
[bug report](https://github.com/Exynos982x-OrangeFox/OrangeFox_Exynos982x/issues/new?template=bug_report.yml)
with your logs.

### 🙏 Credits

[OrangeFox Recovery](https://orangefox.tech) · [TeamWin](https://twrp.me) ·
[LineageOS](https://github.com/LineageOS) · [ExtremeXT](https://github.com/ExtremeXT/android_device_samsung_exynos9820)

<sub>Not affiliated with Samsung or the OrangeFox Recovery team.</sub>
