 # Linux Installation via Boot Method

---

## 📌 Overview
This README explains **how to install Linux using the boot method** (USB/DVD).  
It follows proper **documentation format** and includes **diagrams and figures** for better understanding.

---

## 🛠 Requirements

- Computer / Laptop  
- Linux ISO file (Ubuntu, Fedora, Linux Mint, etc.)
- USB Flash Drive (8 GB or more)
- Bootable USB Tool:
  - Rufus (Windows)
  - Balena Etcher (Windows / Linux / macOS)
- Backup important data ⚠️

---

## 📂 Files Used
```
linux-distro.iso
README.md
```
---

## 🔄 Installation Flow Diagram
```
[Download ISO]
↓
[Create Bootable USB]
↓
[Boot from USB]
↓
[Linux Installer]
↓
[Disk Partitioning]
↓
[Install Linux]
↓
[Restart System]
```
---

## 📥 Step 1: Download Linux ISO

- 1. Visit the official Linux distribution website  
- 2. Download the ISO file

## Example:
- Ubuntu → https://ubuntu.com/download
```
ubuntu-22.04-desktop-amd64.iso
```
---

## 💽 Step 2: Create Bootable USB

### Using Rufus (Windows)

1. Insert USB drive  
2. Open **Rufus**
3. Select Linux ISO file  
4. Choose partition scheme:
   - **MBR** → Legacy BIOS
   - **GPT** → UEFI
5. Click **Start**

### Bootable USB Diagram

[Linux ISO] + [USB Drive]
↓
[Bootable USB]

yaml
Copy code

---

## ⚙️ Step 3: Boot from USB

1. Restart the computer  
2. Press boot menu key:
   - `F12`, `F2`, `ESC`, or `DEL`
3. Select USB device

BIOS / UEFI Boot Menu
├── Hard Disk
├── USB Drive ← Select
└── Network Boot

yaml
Copy code

---

## 🧭 Step 4: Start Linux Installer

After booting:

- Select **Try Linux** (optional)
- Select **Install Linux**

[Welcome Screen]
├── Try Linux
└── Install Linux ←

yaml
Copy code

---

## 💾 Step 5: Disk Partitioning

### Options

- **Erase disk and install Linux** (Beginner)
- **Manual partitioning** (Advanced)

### Common Partitions

/ → Root
/home → User files
swap → Virtual memory

shell
Copy code

### Partition Layout Diagram

| Root (/) | Home (/home) | Swap |

yaml
Copy code

---

## 👤 Step 6: User Configuration

- Username
- Password
- Timezone
- Keyboard layout

Username: areej
Password: ********
Timezone: Asia/Karachi

yaml
Copy code

---

## ⏳ Step 7: Installation Process

- Files are copied
- System configured
- Bootloader installed

Installing ███████░░░░ 70%

yaml
Copy code

---

## 🔁 Step 8: Restart System

1. Installation complete  
2. Remove USB drive  
3. Click **Restart Now**

[Installation Complete]
→ Restart System

yaml
Copy code

---

## ✅ Post-Installation Steps

- Update system
- Install drivers
- Install required software

sudo apt update && sudo apt upgrade

yaml
Copy code

---

## ❗ Troubleshooting

| Issue | Solution |
|------|---------|
| USB not detected | Disable Secure Boot |
| Black screen | Use safe graphics mode |
| Boot menu not opening | Check BIOS settings |

---

## 📚 Conclusion

Linux has been successfully installed using the **boot method**.  
This README can be used as **documentation, assignment, or lab manual**.

---

## ✍️ Author

**Areej Malik**

---
