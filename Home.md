# Welcome to the MX·Link·XP Wiki! 🖥️🐧🪟

**MX·Link·XP** is a smart integration layer between a modern **Linux desktop** and a legacy **Windows XP environment** — allowing you to run each task on the platform where it performs best.
![Tux walk on the bliss (square)](https://github.com/user-attachments/assets/3f9c34ab-f7b9-4013-8b9f-d92a958ccec6)

---

## 🧭 Overview

MX·Link·XP is designed for those who:

- Still rely on legacy Windows XP software (e.g. Winamp, VB6 tools, Office 2003…)
- Trust Linux for modern work (web browsing, file management, printing)
- Want to keep XP **100% offline**, safe, and isolated
- Prefer **virtual machines** over emulation (no Wine!)
- Want tight integration without overengineering

---

## 🧩 Core Concept

The system uses a **shared RAM disk** (`~/ramdisk`) and an `aja.ini` file as a communication channel between XP and Linux.

| XP Side            | Linux Side         |
|--------------------|--------------------|
| `xpserv.exe`       | `ajavahti`         |
| `setup1.exe`       | `iniwriter`, `xpasso` |
| Shortcuts & commands | PDF print handling |
| No network access  | Full desktop power |

🟢 XP runs legacy tasks  
🟢 Linux executes commands, handles files, and prints

---

## 📁 Folder Mapping

In VirtualBox:

- `/home/user` is shared as `Z:\` in XP
- The folder `Z:\MXP` provides access to all integration tools
- XP-side software writes to `aja.ini` in the shared RAM disk
- Linux reads `aja.ini` and performs actions

---

## 🛠️ Installation Flow

1. 🧩 **Extract:**  
   Place the `MXP/` folder at `/home/user/MXP`

2. 🐧 **Run Linux installer:**  
   ```bash
cd ~/MXP/
chmod +x ~/MXP/setup/install.sh
~/MXP/setup/install.sh
```


3. 🖥️ **Set up VirtualBox XP VM:**
   - Enable shared folder `/home/user` as `user`
   - Enable auto-mount
   - Disable networking

4. 🪟 **Inside XP:**
   - Run `Z:\MXP\setup\setup.exe`
   - Follow GUI installer

---

## 🔒 Security Highlights

- XP runs **completely offline**
- No networking = no virus risk
- Printing handled via PDF export to RAM disk
- Linux handles all external communication

---

## 🧠 Philosophy

> Reuse what works.  
> Trust what’s secure.  
> Avoid unnecessary complexity.  
> Own your computing environment.

MX·Link·XP is a bridge between eras — not a compromise.

---

## 🔗 Quick Links

- [Setup Instructions](https://github.com/askofinland/mx-link-xp/blob/main/setup/setup.md)
- [Releases](https://github.com/askofinland/mx-link-xp/releases)
- [Source Code](https://github.com/askofinland/mx-link-xp/tree/main)

---
# 🐞 Known Issues in Version v1.01 (fixed in v1.02)

This page documents known bugs in version **v1.01** of **MX·Link·XP** and how to work around them manually.  
These bugs have been fixed in **v1.02** and later.

---

## ❌ 1. `iniwriter` fails unless run with `sudo`

### 🧠 Cause:
The file `/usr/bin/iniwriter` is installed, but lacks executable permissions for non-root users.  
As a result, the Linux-side tools cannot update `aja.ini` without root privileges.

### ✅ Manual Fix:

Run the following command once in your terminal:

```bash
sudo chmod 755 /usr/bin/iniwriter
```

This gives execute permission to all users and allows the tool to be used without `sudo`.

---

## ❌ 2. `xpserv.exe` is not copied to the Windows XP Startup folder

After rebooting, open Task Manager in Windows XP (Ctrl+Alt+Del → Task Manager), and check under the Processes tab.

You should see:

xpserv.exe

If it's missing, make sure the file exists in the Startup folder.

### 🧠 Cause:
The XP-side installer calls a function (`KopioiKäynnistykseen`) which attempts to copy `xpserv.exe` to the common Startup folder.  
However, the internal logic uses local `lähde` / `kohde` variables, which do not affect the actual copy command in the main function.

As a result, the file is **not copied**, and `xpserv.exe` does **not start automatically** on XP boot.

### ✅ Manual Fix (on Windows XP):

1. Open your shared folder in Windows XP:
   ```
   Z:\MXP\xpserv\
   ```

2. Copy the file:
   ```
   xpserv.exe
   ```

3. Paste it into the Startup folder:
   ```
   C:\Documents and Settings\All Users\Start Menu\Programs\Startup\
   ```

4. Reboot the XP virtual machine.  
   `xpserv.exe` will now run automatically on startup.

---

## ✅ These issues are resolved in version v1.02

- Linux installer now sets correct permissions with:
  ```bash
  chmod 755 /usr/bin/ajavahti /usr/bin/iniwriter /usr/bin/xpasso
  ```

- XP installer now copies `xpserv.exe` directly into the startup folder using reliable shared logic.

---

🧠 If you encounter any other issues, please report them via GitHub Issues.  
Thanks for helping make **MX·Link·XP** better!


## 💸 Support the Project

If you find this project useful and want to support its development,  
consider buying the author a coffee — or a beer 🍻

**PayPal donations welcome:**  
**👉 askofinland@live.com**

Thank you! 🙏

---

Made with ❤️ by someone who still enjoys XP — but lives in Linux.

