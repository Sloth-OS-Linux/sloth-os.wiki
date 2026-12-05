# Installation

The short version: download one file, write it to a USB stick, start the computer from it, and choose **Try Sloth
OS** (nothing changes on your computer) or **Install Sloth OS**. The website has the same guide with pictures:
[download page](https://sloth-os-linux.github.io/download.html).

## System requirements

| | Minimum | Recommended for games |
|---|---|---|
| Computer | 64-bit PC (x86_64) that starts in UEFI mode (almost every PC from 2013 or later) or in the older BIOS mode | |
| Processor | 2 cores | 4 cores or more |
| Memory | 4 GB | 16 GB |
| Disk space | 64 GB | 256 GB SSD or more (games are big) |
| Graphics | Any Intel, AMD or NVIDIA graphics | AMD Radeon RX 400 or newer, Intel Arc or Iris Xe, NVIDIA GeForce GTX 16 / RTX 20 or newer |
| USB stick | 8 GB or more (everything on it is erased) | |
| Internet | Not needed to install; needed later for apps and updates | |

- **No TPM 2.0** and no Microsoft account needed.
- **Older BIOS-only PCs:** Sloth OS takes the whole disk there; installing next to Windows needs UEFI.
- **ARM computers** (Apple Silicon Macs, Snapdragon laptops) are not supported.
- **NVIDIA:** Sloth OS uses NVIDIA's open driver, which supports GeForce GTX 16 / RTX 20 and newer. Older NVIDIA cards
  (GTX 10 series and earlier) are not supported by it yet.

## 1. Download

Get the ISO from the [download page](https://sloth-os-linux.github.io/download.html) (it comes from SourceForge, a
torrent is there too). Optional: check the file with its SHA-256 checksum. On Windows:

```powershell
(Get-FileHash .\sloth-os-2.1-x86_64.iso).Hash
```

## 2. Make the USB stick

- **Fedora Media Writer** (Windows, macOS, Linux): *Select .iso file*, pick the stick, *Write*. 5-15 minutes. It
  checks the stick after writing it.
- **Rufus** (Windows): select the file, *Start*; if it asks, choose **DD Image** mode.
- **Ventoy** (tested with 1.1.18): copy the ISO onto the Ventoy stick and pick it in Ventoy's menu (*Boot in normal
  mode*). With Secure Boot on, Ventoy asks once to enroll its own key.

Tip: some cheap or old USB sticks don't start reliably on every computer. If a computer doesn't start from the stick,
try another stick and a USB 3.0 port before anything else.

## 3. Start from the USB stick

1. Plug the stick in and restart.
2. Press the boot menu key while it starts: usually **F12** (Dell, Lenovo, Acer), **F9** (HP), **F8** or **Esc**
   (ASUS), **F11** (MSI). On Windows you can also hold **Shift** while clicking *Restart*, then *Use a device*.
3. Pick the stick (often "UEFI: …"; on an older BIOS-only PC, the stick's name or "USB HDD").

**Secure Boot can stay on.** On a computer with an NVIDIA card, Sloth OS installs the NVIDIA driver after installing
and asks you to restart. A blue screen ("MOK management") appears once: *Enroll MOK* → *Continue* → *Yes*, type the
password `universalblue`, then *Reboot*. Sloth Center → Drivers and hardware explains it too, and can prepare it again
if you missed it.

## 4. Install

Since 2.2 the installer's first page checks the parts people notice (graphics, Wi-Fi, wired network, sound, the disk,
Bluetooth, the camera) and says whether each one will work, with its name (*Details*). A laptop running on battery
gets a reminder to plug in the charger first.

The installer asks for your language, keyboard and time zone, your name and password, and where to install:

- **The whole disk:** everything on it is erased.
- **Next to Windows:** Windows gets smaller, and a menu at startup lets you choose. Before this, start Windows once and
  turn off *Fast startup*; if your Windows drive is encrypted with BitLocker, have your recovery key ready.
- **Encrypt the disk** (optional): a password is asked every time the computer starts.

Installing takes a few minutes, with a progress bar and plain sentences. After a restart, **Sloth Welcome** opens:
see [First steps](First-steps).

## Already running Sloth OS?

You never need to reinstall for a new version: every release comes as a normal update. See
[Updates and restore points](Updates-and-restore-points).
