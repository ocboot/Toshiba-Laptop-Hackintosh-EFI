# Toshiba Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Toshiba Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Toshiba dynabook G83-FP Portege X30L-G** | - | - | macOS | [Download 7z](https://github.com/ocboot/Toshiba-Laptop-Hackintosh-EFI/releases/download/latest/Toshiba-dynabook-G83-FP-Portege-X30L-G-EFI.7z) · [Details](https://ocboot.com/toshiba-dynabook-g83-fp-portege-x30l-g-efi/) |
| **Toshiba Dynabook Portege X30-G S73-DP** | - | - | macOS | [Download 7z](https://github.com/ocboot/Toshiba-Laptop-Hackintosh-EFI/releases/download/latest/Toshiba-Dynabook-Portege-X30-G-S73-DP-EFI.7z) · [Details](https://ocboot.com/toshiba-dynabook-portege-x30-g-s73-dp-efi/) |
| **Toshiba Dynabook R63 D Portege Z30-C** | - | - | macOS | [Download 7z](https://github.com/ocboot/Toshiba-Laptop-Hackintosh-EFI/releases/download/latest/Toshiba-Dynabook-R63-D-Portege-Z30-C-EFI.7z) · [Details](https://ocboot.com/toshiba-dynabook-r63-d-portege-z30-c-efi/) |

## Model Notes & BIOS Settings

### Toshiba dynabook G83-FP Portege X30L-G

dynabook G83-FP (Portégé X30L-G)

### Toshiba Dynabook Portege X30-G S73-DP

Incomplete setup: brightness keys/slider do not work (use a software utility instead); plugging in an external display after booting outputs video, but causes artifacts/garbled graphics on the internal display.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Toshiba-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
