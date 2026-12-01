# HP ProDesk — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-8-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP ProDesk** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP ProDesk 400 G1** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases/download/latest/HP-ProDesk-400-G1-EFI.7z) · [Details](https://ocboot.com/hp-prodesk-400-g1-efi/) |
| **HP ProDesk 400 G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases/download/latest/HP-ProDesk-400-G2-EFI.7z) · [Details](https://ocboot.com/hp-prodesk-400-g2-efi/) |
| **HP ProDesk 400 G3 DM** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases/download/latest/HP-ProDesk-400-G3-DM-EFI.7z) · [Details](https://ocboot.com/hp-prodesk-400-g3-dm-efi/) |
| **HP ProDesk 400 G4 G5 Desktop Mini** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases/download/latest/HP-ProDesk-400-G4-G5-Desktop-Mini-EFI.7z) · [Details](https://ocboot.com/hp-prodesk-400-g4-dm-efi/) |
| **HP ProDesk 400 G6 SFF** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases/download/latest/HP-ProDesk-400-G6-SFF-EFI.7z) · [Details](https://ocboot.com/hp-prodesk-400-g6-sff-efi/) |
| **HP ProDesk 480 G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases/download/latest/HP-ProDesk-480-G2-EFI.7z) · [Details](https://ocboot.com/hp-prodesk-480-g2-efi/) |
| **HP ProDesk 600 G3 DM** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases/download/latest/HP-ProDesk-600-G3-DM-EFI.7z) · [Details](https://ocboot.com/hp-prodesk-600-g3-dm-efi/) |
| **HP ProDesk 600 G4 SFF** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases/download/latest/HP-ProDesk-600-G4-SFF-EFI.7z) · [Details](https://ocboot.com/hp-prodesk-600-g4-sff-efi/) |

## Model Notes & BIOS Settings

### HP ProDesk 400 G2

Be sure to update to the latest BIOS version first.

Uses a direct DisplayPort (DP) cable with no adapters.

Set iGPU memory (DVMT Pre-Allocated) to 128MB in BIOS.

### HP ProDesk 400 G3 DM

For this iGPU-only mini PC, display output depends heavily on port selection. It was installed using a DP-to-HDMI cable, though a direct DP cable is strongly recommended. VGA theoretically works but has not been tested.

### HP ProDesk 400 G4 G5 Desktop Mini

Special Notes:

The default config in this EFI is set up for a DP-to-HDMI cable. If you are using a direct DP cable, use the right-DP direct (no-adapter) config plist included in the EFI.

The test machine did not have a left DP port. If yours has one, plugging into that port may result in no display since it could not be tested. However, two experimental configs are included for potential dual-display output:
- `config_2dptohdmi.plist` (dual DP-to-HDMI outputs)
- `config_2dp.plist` (dual direct DP outputs)
These are untested estimates and may not work; if they fail, refer to Hackintosh iGPU connector/framebuffer patching guides.

VGA is not supported.

BIOS Settings:
1. Advanced -> Secure Boot Configuration -> Disable Secure Boot and Disable Legacy Boot/CSM
2. Advanced -> Device Options -> Set Video Memory (DVMT Pre-Allocated) to 128MB (supports 4K)

### HP ProDesk 480 G2

EFI for HP ProDesk 480 G2 Desktop (i5-4590).

### HP ProDesk 600 G3 DM

Uses a direct DisplayPort (DP) cable with no adapters.

Set iGPU memory (DVMT Pre-Allocated) to 128MB in BIOS, and be sure to update to the latest BIOS version.

### HP ProDesk 600 G4 SFF

Set iGPU memory (DVMT Pre-Allocated) to 128MB in BIOS. Install using a direct HDMI connection without adapters.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-ProDesk-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
