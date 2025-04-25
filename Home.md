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
   cd ~/MXP/setup
   chmod +x install.sh
   ./install.sh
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

## 💸 Support the Project

If you find this project useful and want to support its development,  
consider buying the author a coffee — or a beer 🍻

**PayPal donations welcome:**  
**👉 askofinland@live.com**

Thank you! 🙏

---

Made with ❤️ by someone who still enjoys XP — but lives in Linux.
