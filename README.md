# The Clover Project — `fleur` Releases

Unofficial **The Clover Project** releases for **Redmi Note 11S 4G** (`fleur` / `miel`) and **POCO M4 Pro 4G** (`fleur_p` / `miel_p`).

> [!NOTE]
> These builds are created primarily for my own personal daily driver use and are shared here as-is. Future updates are not guaranteed — this repository may or may not receive further builds, bug fixes, or security patches going forward.

---

## Supported Devices

| Model | Codename / SKU | NFC |
| :--- | :--- | :---: |
| **Redmi Note 11S 4G** | `fleur` | Yes |
| **Redmi Note 11S 4G** | `miel` | No |
| **POCO M4 Pro 4G** | `fleur_p` | Yes |
| **POCO M4 Pro 4G** | `miel_p` | No |

---

## Prerequisites

- Unlocked bootloader.
- **Required Firmware:** Latest stock **HyperOS 1.0 (Android 13)** firmware (`V816.0.9.0.TKEMIXM` or newer regional equivalent).
- **Recovery:** Recovery image (`boot.img`).
- Back up your important data before performing a clean flash.

---

## Flashing Instructions

### Clean Flash (First Time / Switching ROMs)

1. Download the latest ROM `.zip` and `boot.img` from the [Releases](../../releases) page.
2. Reboot to **Bootloader (Fastboot)**:
   ```bash
   adb reboot bootloader
   ```
3. Flash the recovery boot image:
   ```bash
   fastboot flash boot boot.img
   fastboot reboot recovery
   ```
4. In recovery, select **Factory reset → Format data / factory reset**.
5. Select **Apply update → Apply from ADB** and sideload the ROM:
   ```bash
   adb sideload CloverProject-*.zip
   ```
6. Select **No** if asked to reboot into recovery.
7. Select **Reboot system now**.

### Dirty Flash (Updating from a Previous Clover Release)

> If you are using KernelSU, Apatch, or Magisk, **disable any modules first** before flashing.

1. Reboot to **Recovery**:
   ```bash
   adb reboot recovery
   ```
2. Select **Apply update → Apply from ADB** and sideload the new release:
   ```bash
   adb sideload CloverProject-*.zip
   ```
3. *(Optional)* Re-flash any custom kernel / root zip after switching slots if needed.
4. Select **Reboot system now**.

---

## Sources

| Component | Repository |
| :--- | :--- |
| **Device Tree** | [PreDexine/android_device_xiaomi_fleur](https://github.com/PreDexine/android_device_xiaomi_fleur) |
| **Kernel Source** | [PreDexine/android_kernel_xiaomi_mt6781](https://github.com/PreDexine/android_kernel_xiaomi_mt6781) |
| **Vendor Tree** | [PreDexine/vendor_xiaomi_fleur](https://github.com/PreDexine/vendor_xiaomi_fleur) |
| **MTK IMS** | [techyminati/android_vendor_mediatek_ims](https://github.com/techyminati/android_vendor_mediatek_ims) |
