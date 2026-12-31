
<div align="center">

# ⚡ A21s LOS24 Kernel — KernelSU-Next

**A custom Linux 4.19 kernel for the Samsung Galaxy A21s, built for LineageOS 24.0 and rooted with KernelSU-Next.**

![Device](https://img.shields.io/badge/Device-SM--A217F-1f6feb?style=for-the-badge&logo=samsung&logoColor=white)
![SoC](https://img.shields.io/badge/SoC-Exynos%20850-8b5cf6?style=for-the-badge&logo=arm&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-4.19.325-f59e0b?style=for-the-badge&logo=linux&logoColor=white)
![ROM](https://img.shields.io/badge/ROM-LineageOS%2024.0-22c55e?style=for-the-badge&logo=android&logoColor=white)
![Root](https://img.shields.io/badge/Root-KernelSU--Next-ef4444?style=for-the-badge&logo=shield&logoColor=white)

![Build](https://img.shields.io/badge/Build-GitHub%20Actions-2563eb?style=for-the-badge&logo=githubactions&logoColor=white)
![Status](https://img.shields.io/badge/Status-Boots%20%2B%20Rooted-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-GPL--2.0-6b7280?style=for-the-badge)

</div>

---

## 📖 What is this?

A GitHub Actions build system that compiles a **bootable, root-enabled kernel** for the **Samsung Galaxy A21s (SM-A217F)** running **LineageOS 24.0**.

It takes the official LineageOS kernel source, integrates **KernelSU-Next**, applies the compatibility work needed for a 4.19 non-GKI kernel, and produces a kernel image plus a ready `boot.img` you can flash.

> 🎯 Goal: a kernel that **boots**, **roots**, and **passes Play Integrity** — without breaking Wi-Fi, the panel, or the banking apps.

---

## 📱 Target device

| Item | Value |
| --- | --- |
| Device | Samsung Galaxy A21s |
| Model | SM-A217F / SM-A217M / SM-A217N |
| SoC | Exynos 850 (Exynos 3830) |
| Kernel | 4.19.325 (non-GKI, arm64) |
| ROM | LineageOS 24.0 (Android 17) |
| Partitions | A-only (no A/B slots) |

---

## ✨ Features

| | Feature | Notes |
| --- | --- | --- |
| 🛡️ | **KernelSU-Next** | Legacy branch, pinned to a commit so every build is identical |
| 🔧 | **Two hook modes** | `manual` (patched call sites) or `kprobes` |
| 🧠 | **ZRAM + LZ4** | Compressed swap, helps a lot on 4 GB devices |
| 🚀 | **Optional CPU overclock** | Raise the top OPP by 1–10% (voltage untouched) |
| 🏷️ | **Custom kernel name** | Shows up in `uname -r`, e.g. `4.19.325-@Mohammed_a21s_Legend` |
| 📦 | **Reproducible output** | Image, config, `boot.img`, logs, manifest, SHA-256 |

---

## 🧩 Workflows

| File | Purpose |
| --- | --- |
| `.github/workflows/build-ksu+overclock.yml` | 🥇 **Main workflow** — KernelSU-Next kernel + optional overclock + `boot.img` |
| `.github/workflows/build.yml` | Plain kernel build, no root |

> ⚠️ The folder must be `.github/workflows` in **lowercase**. GitHub ignores anything else.

---

## 🎛️ Build inputs

| Input | Default | Description |
| --- | --- | --- |
| `ksu_ref` | `aff55cb161b41be6668079b32db9b8609c7640fa` | KernelSU-Next commit. Pinned on purpose — don't float it. |
| `name_tag` | `-@Mohammed_a21s_Legend` | Appended to the kernel release string. Empty = stock string. |
| `hook_mode` | `manual` | `manual` = patched call sites, `kprobes` = kprobe hooks |
| `cpu_oc_pct` | `0` | Raise the top CPU OPP by this percent (0 = off, max 10). **Voltage is not changed.** |
| `make_boot` | `true` | Build `boot-ksu.img` from `.github/reference/stock-boot.img` |

---

## ▶️ How to build

1. Put the **stock boot image** at `.github/reference/stock-boot.img`
   *(only needed if `make_boot` is on)*
2. Go to **Actions → A21s LOS24 KernelSU-Next by Mohammed → Run workflow**
3. Pick the inputs and run
4. Wait ~40–90 minutes ☕
5. Download the artifact from the run

### 📤 Outputs

```
Image-A21s-<date>          # raw arm64 kernel image
Image-A21s-<date>.config   # the exact resolved .config
boot-ksu.img               # flashable boot image (when make_boot = true)
manifest.json              # build metadata
SHA256SUMS.txt             # checksums
logs/                      # full build log
```

---

## 🔥 How to flash

**Back up your current boot partition first.**

```bash
adb shell su -c 'dd if=/dev/block/by-name/boot of=/sdcard/boot-backup.img'
```

Then, in **TWRP**:

1. **Install → Install Image → select `boot-ksu.img`**
2. Choose the **Boot** partition
3. Swipe to flash
4. Reboot to system

Or with `dd`:

```bash
adb push boot-ksu.img /sdcard/
adb shell su -c 'dd if=/sdcard/boot-ksu.img of=/dev/block/by-name/boot'
adb reboot
```

---

## ✅ Verify it worked

```bash
adb shell uname -r
# 4.19.325-@Mohammed_a21s_Legend

adb shell "dmesg | grep -iE 'disagrees about version|no symbol version'"
# empty output = clean
```

- Open **KernelSU** → the home screen should show **Working**
- Run `su` in Termux → a root prompt should appear
- Play Integrity → check with a checker app

---

## 🐛 Known issues

| Issue | Cause | Fix |
| --- | --- | --- |
| Run fails at **"Overclock top CPU OPP (optional)"** | The step looks for the OPP table in `arch/arm64/boot/dts/exynos/`, but this tree keeps device trees under `arch/arm64/boot/dts/samsung/a21s/` | Leave `cpu_oc_pct = 0`, or point the search at the correct path |
| Workflow in `.github/Workflows/` never runs | GitHub only reads lowercase `workflows` | Rename the folder |

---

## 🧠 Notes

- **Modules are a non-issue here.** The A21s LineageOS defconfig builds **zero loadable modules** — everything is built into the kernel. So the release string does not have to match the ROM's for anything to work.
- **A successful build does not prove it boots.** Flash with a backup ready.
- **Overclock without voltage change** is mild by design. Push it too far and you get instability, not a faster phone.

---

## 🙏 Credits

| Who | What |
| --- | --- |
| **LineageOS** | Kernel source (`android_kernel_samsung_exynos850`) |
| **KernelSU-Next** | Root framework |
| **osm0sis** | AnyKernel3 |
| **physwizz** | Exynos 850 kernel work and reference builds |
| **samsungexynos850** | Exynos 850 community trees |

---

## ⚠️ Disclaimer

> Flashing a custom kernel can **break boot**, **void your warranty**, and **trip Knox**.
> Back up your `boot.img` before flashing anything.
> You are responsible for what you flash. If it bricks, that's on you — not on the people listed above.

<div align="center">

**Built by [@Mohammed-a21s-legend](https://t.me/Mohammed-a21s-legend)** 🛠️

⭐ If this helped you, star the repo.

</div>
