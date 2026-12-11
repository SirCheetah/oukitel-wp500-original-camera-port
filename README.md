# Oukitel WP500 – Stock Camera & IR Night Vision Port (GSI)

![Device](https://img.shields.io/badge/Device-Oukitel%20WP500-orange)
![SoC](https://img.shields.io/badge/SoC-MediaTek%20Dimensity%208300-blue)
![Target](https://img.shields.io/badge/Target-Treble%20%2F%20GSI%20ROMs-brightgreen)

A working port of the original **Oukitel WP500** stock camera application—including **functional IR Night Vision**—for Project Treble / GSI ROMs.

> [!IMPORTANT]
> This port is built and tested for the standard **Oukitel WP500** (108 MP Main + 8 MP IR Night Vision + 2 MP Macro + 32 MP Front).  
> If you are using the **Oukitel WP500 Ultra** (which includes an additional Thermal Imaging camera), thermal features are **untested / not included** unless stated otherwise in the release notes.

---

## What Works / Status

- [x] **108 MP Main Camera** (Photo & Video)
- [x] **8 MP IR Night Vision Camera** (including IR LEDs)
- [x] **32 MP Front Camera**
- [x] **2 MP Macro / Auxiliary Sensors** *(verify/adjust)*
- [x] **Photo & Video Saving / Gallery Preview**
- [ ] **Known Issues:** `[Write "None" or list any bugs, e.g. Slow Motion / AI Mode / Portrait crash]`

---

## Tested Environment & Requirements

| Component | Details |
| :--- | :--- |
| **Device** | Oukitel WP500 (`Dimensity 8300`) |
| **Package Type** | `[e.g. Magisk / KernelSU / APatch Module (.zip) or APK]` |
| **Tested GSI ROM** | `[e.g. TrebleDroid AOSP / LineageOS 23 / Android 16 GSI]` |
| **Stock Firmware Base** | `[e.g. Stock Android 16 – Build Number if known]` |
| **Root Required** | `[Yes (Magisk / KernelSU / APatch) / No]` |
| **SELinux Status** | `[e.g. Works on Enforcing / Requires Permissive]` |

---

## Download

Download the latest release package directly from the Releases tab:

👉 **[Download Latest Release](../../releases/latest)**

---

## Installation

1. Download the latest `[.zip / .apk]` file from the [**Releases**](../../releases/latest) page.
2. `[If Magisk/KernelSU/APatch module:]` Open **Magisk / KernelSU / APatch** → **Modules** → **Install from storage** and select the downloaded `.zip`.
3. `[Optional: If any Treble / Phh Settings are needed, e.g. MediaTek / Camera2 fixes, list them here or delete this step.]`
4. Reboot your device.
5. Open the Camera app and grant all required permissions (Camera, Microphone, Storage/Photos).

---

## Troubleshooting & Bootloop Recovery

> [!WARNING]
> **Flash at your own risk!** While tested on the environment above, differences between GSI ROMs or vendor versions can occasionally cause issues or bootloops.

If your device gets stuck in a bootloop after flashing the module:

* **Option 1 (Safe Mode):** Reboot and hold **Volume Down** during boot to enter Android Safe Mode (this automatically disables Magisk modules).
* **Option 2 (ADB during boot):** Connect your phone to a PC and run:
  ```bash
  adb wait-for-device shell magisk --remove-modules
  ```
  *(For KernelSU / APatch, boot into recovery/safe mode or disable modules via your root manager's recovery method.)*

---

## Credits & Disclaimer

* **Oukitel** for the original stock camera APK and vendor libraries.
* Ported, patched, and packaged by **[Dein Name / Handle]**.
* This project is not affiliated with Oukitel. Proprietary binaries belong to their respective owners.
