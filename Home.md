# 🚀 Welcome to MX·Link·XP

<p align="center">
  <img src="https://github.com/user-attachments/assets/3f9c34ab-f7b9-4013-8b9f-d92a958ccec6" alt="Tux on Bliss">
</p>

---

## 🧠 What Is MX·Link·XP?

**MX·Link·XP** is a **bridge between two operating systems**:  
🪟 **Windows XP** for legacy software and classic UI — 🐧 **Linux** for modern tools and tasks.

It connects a clean, offline Windows XP virtual machine to your Linux desktop. You can use familiar XP programs and interface — while launching modern Linux apps for browsing, printing, or editing.

> **Enjoy the traditional XP desktop — enhanced with modern Linux applications.**

Stay productive, secure, and compatible — all at once.

---

## 👤 Who Is It For?

**MX·Link·XP** is for anyone who:

- 🧓 Still needs to run **legacy Windows XP software** (e.g. Winamp, VB6 apps, Office 2003…)
- 🔐 Wants to keep XP **100% offline** — no risk of viruses or updates
- 🐧 Trusts **Linux** for internet access, file management, printing, etc.
- 💾 Has an old computer that can't run Windows 11 — but runs XP + Linux perfectly
- ⚙️ Prefers **VirtualBox over Wine** for better isolation and compatibility
- 🧠 Wants a simple, smart setup — without dual booting or constant tweaking
- 🚀 Wants XP to stay **fast and stable**, without registry cleaners, antivirus, or reinstalls

> Whether you're a retro enthusiast, a professional with XP-only tools,  
> or just someone who wants to reuse good hardware — **MX·Link·XP is for you.**

---

## 🧩 How It Works

**MX·Link·XP** creates a tight connection between Linux and a Windows XP virtual machine — where **both sides** have background tools that listen and respond to each other.

| 💻 Windows XP               | 🐧 Linux                        |
|----------------------------|---------------------------------|
| Runs legacy programs       | Runs modern apps               |
| No internet access         | Handles internet & printing    |
| Classic XP user interface  | Modern Linux desktop           |
| Starts Linux apps from XP  | Can trigger XP apps from Linux |

- You use **Linux as your main desktop**, while XP runs in **seamless mode** — XP windows blend into your Linux environment.
- Both systems run helper programs ("servers") that monitor shared files.
- Shortcuts and file associations allow you to open content with the right OS automatically.

> 🧠 The result: one desktop, two operating systems, working together — efficiently and securely.

---

## 📁 Folder Mapping

To enable smooth communication between Linux and XP, **a shared folder is used inside VirtualBox**.

| Linux Path                 | XP Drive Letter | Purpose                              |
|---------------------------|-----------------|--------------------------------------|
| `/home/yourname`          | `Z:\` *(default)* | Main shared folder                   |
| `/home/yourname/MXP`      | `Z:\MXP`        | MX·Link·XP tools and binaries        |
| `/home/yourname/ramdisk`  | `Z:\ramdisk`    | Shared RAM disk for command handling |

- In VirtualBox settings, enable **Shared Folder**:
  - Path: `/home/yourname`
  - Name: `user`
  - ✅ Auto-mount

- The **XP side sees** this as a new drive, usually `Z:\` — but your system may assign a different letter (e.g. `E:\`, `F:\`, etc.)

> 📝 Adjust shortcuts and settings if the drive letter is different.

---

## 🛠️ Quick Installation Guide

This guide shows how to set up **MX·Link·XP** from scratch.

---

### 1️⃣ Install Linux (recommended: MX Linux 23.x)

- Download MX Linux: https://mxlinux.org/download-links/
- Install it as your main operating system.

---

### 2️⃣ Install Google Chrome

- Go to: https://www.google.com/chrome/
- Download the `.deb` version (for Debian/Ubuntu)
- Open your Downloads folder
- Double-click the `.deb` file to launch the installer
- Click **Install**, then set Chrome as default browser in settings

---

### 3️⃣ Install the Latest VirtualBox

❗ **Do not use the version from MX Linux’s package manager** — it may be outdated.

1. Go to: https://www.virtualbox.org/wiki/Linux_Downloads  
2. Download the **Debian 12 (bookworm)** `.deb` installer  
3. Also download the **Extension Pack**

Open your **Downloads** folder:

- Double-click the `.deb` file → it opens the installer
- Click **Install** and wait until it's done
- Then double-click the **Extension Pack** file

- VirtualBox opens and prompts for installation  
- Accept the license and click **Install**

---

📦 **Final step (required once):**  
Open a terminal and add your user to the `vboxusers` group:

```bash
sudo usermod -aG vboxusers yourusername
```

> 🔄 Then log out and back in (or reboot) to apply the group change.

---

### 4️⃣ Install Windows XP in VirtualBox

- Use your own Windows XP ISO and license  
- Allocate **1024 MB RAM** (or more if needed)  
- Disable networking in the VM settings

- Add a **shared folder**:
  - Path: `/home/yourname`
  - Name: *(yourname)*
  - ✅ Enable **Auto-mount**

After installation:

- Start Windows XP and open **"My Computer"**
- Make sure your `/home/yourname` folder from Linux appears as a drive (e.g., `Z:\`)
  > 💡 If it's a different letter (e.g., `E:\`, `F:\`), adjust accordingly in the next steps

- In **VirtualBox Manager**, create a **desktop shortcut** for your XP virtual machine  
  → Make sure the shortcut name includes **"XP"**
---

### 5️⃣ Download MX·Link·XP

🔽 Download the package:  
[MX·Link·XP v1.03 (current version at time of writing)](https://github.com/askofinland/mx-link-xp/archive/refs/tags/v1.03.zip)

> 📌 **Check for the latest version here:**  
> [https://github.com/askofinland/mx-link-xp/releases](https://github.com/askofinland/mx-link-xp/releases) → under the **Assets** section

1. Extract the ZIP file  
2. Rename the extracted folder:  
   `mx-link-xp-1.03` → `MXP`  
3. Move the folder to your home directory:  
   `/home/yourname/MXP`

> 📁 This folder contains all integration tools for both Linux and XP.
---
### 6️⃣ Run Linux Installer

Open a terminal and run the following commands:

```bash
cd ~/MXP/
chmod +x setup/install.sh
./setup/install.sh
```

> This installs the required Linux-side tools: `ajavahti`, `xpasso`, and `iniwriter` into `/usr/bin`

---

### 7️⃣ Run XP Installer

Inside Windows XP:

- Open the shared folder `Z:\MXP\setup\`
- Double-click `setupXP.exe`
- Follow the graphical installer

---

## 💸 Support the Project

If you find this project useful and want to support its development,  
you can send a donation via PayPal to:

**askofinland@live.com**

Thank you! 🙏



