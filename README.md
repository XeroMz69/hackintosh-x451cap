# Asus X451CAP — Sonoma / Sequoia experimental EFI
![Asus X451CAP](https://res.cloudinary.com/dqtxbncky/image/upload/v1665748851/Screenshot_at_Oct_14_19-59-35_jxqph6.png)

## Hardware
- Intel Core i3-3217U (Ivy Bridge)
- Intel HD Graphics 4000
- Realtek ALC270 (layout-id 28)
- Realtek Ethernet (the current EFI uses RealtekRTL8100.kext; verify the exact PCI device)
- ELAN touchpad
- Intel Dual Band Wireless-AC 7260HMW Wi-Fi (replacement for Atheros AR5B125/AR9485)

## EFI target and limitations
- OpenCore 1.0.8
- SMBIOS spoof: MacBookPro15,2. The real CPU is Ivy Bridge and is not natively supported by Sonoma or Sequoia.
- Boot argument `-igfxvesa` is retained for installer/basic display compatibility. HD 4000 acceleration is unavailable until a compatible post-install legacy graphics root patch is applied.
- Sonoma/Sequoia need OpenCore Legacy Patcher root patches after installation. This EFI by itself does not install those system-volume patches and boot success is not guaranteed.
- Intel 7260 is configured with the official `AirportItlwm` Sonoma 14.4 build to use the native macOS Wi-Fi menu without HeliPort. The laptop runs Sonoma 14.8.9, which is not explicitly certified by this package; Wi-Fi may fail to scan/connect. Keep a backup EFI. Do not load `itlwm` alongside `AirportItlwm`.
- Intel Bluetooth kexts were intentionally removed; Bluetooth is not configured in this repository EFI.
- AR9485 is unsupported for Wi-Fi scanning on Monterey and later; its legacy kext chain is removed. HoRNDIS remains enabled for USB tethering.
- Sleep and Sonoma/Sequoia hardware behavior remain unverified.

## Main kext versions in this EFI
- Lilu 1.7.2, WhateverGreen 1.7.1, AppleALC 1.9.8
- VirtualSMC 1.3.8, VoodooPS2 2.3.7, ECEnabler 1.0.6
- AMFIPass 1.4.1, CryptexFixup 1.0.5, RestrictEvents 1.1.6

Keep a backup of the known-working EFI. Test from USB first; do not overwrite the internal EFI until installation and post-install root patches have been tested.
