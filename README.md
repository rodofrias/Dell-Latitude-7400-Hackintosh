# Dell Latitude 7400 Hackintosh

OpenCore EFI configuration for the **Dell Latitude 7400** running macOS Tahoe.

## System Specifications

| Component | Specification |
|---|---|
| Laptop | Dell Latitude 7400 |
| CPU | Intel Core i7-8665U |
| GPU | Intel UHD Graphics 620 |
| RAM | 20 GB DDR4 2400 MHz |
| Wi-Fi | Broadcom BCM4360 |
| Bluetooth | Broadcom BCM20702B0 |
| Audio | Intel Cannon Point-LP |
| Bootloader | OpenCore 1.0.6 |
| SMBIOS | MacBookPro16,1 |
| macOS | Tahoe 26.7.4 |

## Working Features

The following features have been tested on this configuration:

- [x] Intel UHD Graphics 620
- [x] Wi-Fi
- [x] Bluetooth
- [x] AirDrop
- [x] Handoff
- [x] Internal audio
- [x] Trackpad (I2C)
- [x] Keyboard and brightness controls
- [x] Battery status
- [x] Sleep and wake
- [x] USB ports

## Installation Guide

### 1. Requirements

- Dell Latitude 7400.
- USB drive formatted as FAT32.
- OpenCore EFI files from this repository.
- A working macOS installation or macOS recovery environment.

### 2. Prepare the USB drive

1. Format the USB drive as FAT32.
2. Copy the `EFI` folder from this repository to the USB drive.
3. Verify that the following files exist:

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/
    ├── Drivers/
    ├── Kexts/
    ├── Resources/
    ├── Tools/
    ├── OpenCore.efi
    └── config.plist
```

### 3. Configure SMBIOS

**IMPORTANT:** Do not use another person's SMBIOS identifiers.

Generate your own SMBIOS values using GenSMBIOS and update the `PlatformInfo` section of `config.plist` before booting.

Required values include:

- SystemSerialNumber
- MLB
- SystemUUID
- ROM

### 4. Boot macOS

1. Connect the USB drive to the laptop.
2. Enter the Dell boot menu.
3. Select the USB UEFI boot option.
4. Choose the macOS installer or existing macOS installation from OpenCore.

Always keep a backup of your original EFI before making changes.

## Important Notes

- This EFI was tested on a Dell Latitude 7400 with the hardware specifications listed above.
- Different hardware revisions may require additional configuration.
- Do not assume this EFI will work without modifications on other Dell models.
- Always generate your own SMBIOS identifiers.

## Credits

OpenCore development team and the Hackintosh community.

## Disclaimer

This project is provided for educational and experimental purposes. Use it at your own risk.

Apple, macOS and related trademarks belong to Apple Inc.

## Hardware Screenshots

The following screenshots show the hardware recognized and working under macOS Tahoe 26.7.4.

### System Overview

![Dell Latitude 7400 - macOS Tahoe](General.png)

### Wi-Fi

![Broadcom BCM4360 Wi-Fi working](WiFi-sin-datos-de-red.png)

- Driver: AirPort_BrcmNIC
- PHY Mode: 802.11ac
- Connection: Wi-Fi

### Bluetooth

![Broadcom BCM20702B0 Bluetooth working](Bluetooth.png)

- Chipset: BCM20702B0
- Firmware: v150 c9317
- Status: Enabled
- Transport: USB
