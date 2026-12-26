# Samsung Galaxy A21s — Custom Kernel Installation Guide

> **⚠️ Important Requirement:**  
> You **MUST** be on **ROM version `22.12`** before flashing this modified boot image. Flashing it on any other ROM version may cause a bootloop or brick your device.

---

## ⚠️ Disclaimer
* Your warranty is now void.
* I am **NOT** responsible for bricked devices, bootloops, dead SD cards, thermonuclear war, or anything going wrong with your device.
* Make sure you have a clean backup of your data and stock `boot.img` before proceeding.
* **Flash at your own risk!**

---

## 📥 Downloads Required
1. **Custom Recovery** (TWRP / OrangeFox for Galaxy A21s)
2. **ROM** — **Version `22.12` ONLY**
3. **Modified Boot Image** (`boot.img` provided in this release)

---

## 🚀 Installation Steps

Follow these steps in the exact order below:

1. **Download the Files**
   * Download the **Recovery**, **ROM (v22.12)**, and the **Modified `boot.img`**.

2. **Install the ROM**
   * Boot into your custom **Recovery** and flash the **ROM (`v22.12`)**.

3. **Boot into Fastboot / Download Mode**
   * Reboot your device into **Fastboot** mode (or fastbootd from recovery if required).

4. **Flash the Modified Boot Image**
   * Connect your phone to your PC and run the following command in your terminal/CMD:
     ```bash
     fastboot flash boot boot.img
     ```
   * *(Replace `boot.img` with the exact filename of the modified boot image you downloaded.)*

5. **Format Data**
   * Reboot back into **Recovery** and perform a **Format Data** (`Wipe` > `Format Data` > type `yes`).  
   * ⚠️ *This will erase all internal storage data.*

6. **Reboot to System**
   * Reboot your device to **System**. The phone will now boot up with the ROM and the modified kernel/boot image!
   * *Note: The first boot may take a few minutes.*

---

### 👨‍💻 Developer & Support
* **By:** Mohammed Hani
* **Telegram:** `@Mohammed_a21s-Legend`
