<div align="center">

<img width="1200" alt="AlmaLinux 10 for WSL" src="./assets/almalinux-10-wsl-banner.svg" />

# 🌀 AlmaLinux 10 for WSL

### Build the Linux desktop you want on Windows

Run a clean **AlmaLinux 10** environment inside **WSL2**, then build your preferred desktop environment on top of it.

**KDE Plasma • GNOME • Xfce • MATE • Cinnamon • and more**

[![AlmaLinux](https://img.shields.io/badge/AlmaLinux-10-000000?logo=almalinux&logoColor=white)](https://almalinux.org/)
[![WSL](https://img.shields.io/badge/Windows-WSL2-0078D4?logo=windows11&logoColor=white)](https://learn.microsoft.com/windows/wsl/)
[![Release](https://img.shields.io/github/v/release/vinberg88/almalinux?label=Release)](https://github.com/vinberg88/almalinux/releases/latest)
[![GitHub](https://img.shields.io/badge/GitHub-vinberg88-181717?logo=github)](https://github.com/vinberg88)

</div>

---

# 🖥️ Desktop environments

> **This is the main focus of the repository.** Each desktop will get its own installation guide, launcher notes, screenshots and WSL-specific fixes as testing continues.

| Desktop | Status | Display / Session | Guide |
|:---|:---:|:---|:---:|
| 💠 **KDE Plasma 6** | ✅ Working | X410 / X11 | DONE AND WORKING |
| 🌀 **GNOME** | 🧪 Testing | WSLg / X11 / Wayland | DONE AND WORKING |
| 🐭 **Xfce** | 🔜 Planned | X11 | 🚧 Coming |
| 🟢 **MATE** | 🔜 Planned | X11 | DONE AND WORKING |
| 🍥 **Cinnamon** | 🔜 Planned | X11 | 🚧 Coming |
| 🐦 **Budgie** | 🔜 Planned | X11 | 🚧 Coming |
| 🌌 **Deepin Desktop** | 🔜 Planned | X11 / Wayland experiments | 🚧 Coming |
| 🧩 **More desktops** | 🔜 Planned | WSLg / X410 | 🚧 Coming |

---

## 🚀 About this project

This repository is dedicated to running **AlmaLinux 10 on Windows Subsystem for Linux 2** and experimenting with complete Linux desktop environments.

The idea is simple:

> Start with a clean AlmaLinux base and install the desktop environment you actually want.

AlmaLinux provides a stable, enterprise-grade, RHEL-compatible RPM-based foundation while WSL2 makes it possible to run Linux directly alongside Windows.

The repository will gradually contain:

- 🖥️ Desktop installation guides
- 🚀 Desktop launch scripts
- 🪟 X410 and X11 configuration
- 🧊 WSLg configuration
- 🔊 Audio fixes and notes
- ⚙️ systemd integration
- 🧪 Wayland experiments
- 🛠️ WSL-specific troubleshooting
- 📸 Screenshots and examples

---

# 💠 NIRI FOR ALMALINUX 10.3 - WSL

ALMALINUX 10 and NIRI - WSL - Install NIRI via ALMALINUX 10 - Windows - GITHUB - YOUTUBE - 2026

Install NIRI via AlmaLinux 10 - https://github.com/vinberg88/almalinux/blob/main/Almalinux-10-NIRI.txt

How to install NIRI via AlmaLinux 10 - https://www.youtube.com/watch?v=YPMWYO-0O0Q

Download AlmaLinux 10 for WSL: https://github.com/vinberg88/almalinux

Here are more desktops for WSL: https://github.com/vinberg88


<p align="center">
<a href="https://github.com/vinberg88/almalinux/blob/main/Almalinux-10-NIRI.txt">
<img width="1920" height="1080" alt="Almalinux-10-NIRI" src="https://github.com/user-attachments/assets/6211703b-87b0-4d1b-b7d7-ac53c0af7d98" />
</p>

About AlmaLinux 10 for WSL - https://almalinux.org - 2026

AlmaLinux OS is an open-source, community-driven Linux operating system that fills the gap left by the discontinuation
of the CentOS Linux stable release. AlmaLinux OS is an Enterprise Linux distro, binary compatible with RHEL®, and guided and built
by the community. As a standalone, completely free OS, AlmaLinux OS enjoys $1M in annual sponsorship from CloudLinux Inc. and support
from more than 25 other sponsors. Ongoing development efforts are governed by the members of the community. The AlmaLinux OS 
Foundation is a 501(c)(6) non-profit created for the benefit of the AlmaLinux OS community.

About NIRI - https://niri-wm.github.io https://duxlabs.dev - 2026

Niri is not your typical tiling window manager. It describes itself as a "scrollable tiling Wayland compositor," and that one word, 
scrollable changes everything. Traditional tiling WMs like i3 or Sway divide your screen into a fixed grid. Every time you open a new window,
all the existing ones get reshuffled and resized. If you have ever lost track of your editor because Firefox decided to squish it into
a 200-pixel-wide column, you know exactly how jarring that can be. Niri works differently. Windows are arranged in columns on an infinite 
horizontal strip that extends to the right. Opening a new window never causes existing windows to resize. You simply scroll sideways to bring
other windows into view, much like flipping through pages on a tablet.

More Stuff for WSL - https://github.com/vinberg88

Regards Mattias Vinberg - AlmaLinux 10 - NIRI - Windows 11 - Linux - WSL - 2026 - SWEDEN

---

# 💠 KDE 6 PLASMA FOR ALMALINUX 10.2 - WSL

<img width="1920" height="1080" alt="Almalinux-10-KDE6" src="https://github.com/user-attachments/assets/edf8aa35-d293-4352-bd0a-7942c2554fa2" />

Download ALMALINUX 10 HERE FOR WSL: https://github.com/vinberg88/almalinux/releases

Install KDE 6 via AlmaLinux 10 VIA GITHUB: https://github.com/vinberg88/almalinux/blob/main/Almalinux-10-KDE6.txt

How to install KDE 6 via AlmaLinux 10 - MOVIE VIA YOUTUBE: https://www.youtube.com/watch?v=i6U-nmA_kS8

### ✅ Tested and working on AlmaLinux 10

KDE Plasma 6 works very well with **X410** when the complete Plasma session is forced onto the external X server.

This avoids the common WSL situation where parts of Plasma open through **WSLg** while other parts appear inside **X410**.

Example launcher:

```bash
kde6-x410 start
```

Planned KDE content:

- KDE Plasma 6 installation guide
- X410 launcher
- WSLg isolation
- Audio configuration
- Full Plasma desktop session
- Troubleshooting
- Screenshots

---

# 🌀 GNOME AND ALMALINUX 10.2 - WSL

<img width="1920" height="1080" alt="Almalinux-10-GNOME" src="https://github.com/user-attachments/assets/51d13e86-c003-49a3-ab17-f81b4059b111" />

Download ALMALINUX 10 HERE FOR WSL: https://github.com/vinberg88/almalinux/releases

Install GNOME via AlmaLinux: https://github.com/vinberg88/almalinux/blob/main/Almalinux-10-GNOME.txt

How to install GNOME via AlmaLinux 10 - MOVIE VIA YOUTUBE: https://www.youtube.com/watch?v=romOjF4nSlY

Planned GNOME content - Tested - OK - 2026

- GNOME installation ✅
- GNOME session launcher ✅
- X410 testing ✅
- WSLg testing ✅
- X11 sessions ✅
- Mutter / nested Wayland ✅
- Audio ✅
- Display configuration ✅

### ✅ Tested and working on AlmaLinux 10 and GNOME.

GNOME testing will focus on both traditional and modern display configurations.

---

# 🐭 Xfce

A lightweight desktop environment that should be especially suitable for WSL and external X servers.

**Status:** 🔜 Planned

---

# 🟢 MATE Desktop Via ALMALINUX 10.2 - WSL

<img width="1920" height="1080" alt="Almalinux-10-MATE" src="https://github.com/user-attachments/assets/d598406d-c057-44b7-b9a4-db7e8949a40c" />

Download ALMALINUX 10.2 FOR WSL: https://github.com/vinberg88/almalinux/

Install MATE via AlmaLinux https://github.com/vinberg88/almalinux/blob/main/Almalinux-10-MATE.txt

How to install MATE via AlmaLinux 10 - YOUTUBE: https://www.youtube.com/watch?v=27VgfyZk1KM

### ✅ Tested and working on AlmaLinux 10

A traditional Linux desktop with relatively low resource usage and good X11 compatibility.

**Status:** 🔜 Planned

---

# 🍥 Cinnamon

The Cinnamon desktop will also be tested with AlmaLinux under WSL2.

**Status:** 🔜 Planned

---

# 🐦 Budgie

Budgie is planned as another desktop option for testing on the AlmaLinux WSL base.

**Status:** 🔜 Planned

---

# 🌌 Deepin Desktop

Deepin Desktop Environment will be explored if suitable packages and dependencies are available for AlmaLinux 10.

**Status:** 🔜 Planned / Experimental

---

## 🧰 Why AlmaLinux on WSL?

Using AlmaLinux inside WSL gives you a useful environment for development, Linux administration and desktop experiments:

- 🏢 Enterprise-oriented Linux environment inside Windows
- 📦 RPM / DNF package management
- ⚙️ `systemd` support through modern WSL
- 🐧 Full Linux command-line environment
- 🖥️ Linux GUI applications through WSLg
- 🪟 Full desktop experiments through X servers such as X410
- 🔧 Good environment for RHEL-compatible development and testing
- 🧪 A clean platform for experimenting with different desktops

---

## ✅ Requirements

Recommended environment:

- Windows 11
- WSL2
- `systemd` enabled
- AlmaLinux 10
- WSLg for individual Linux GUI applications
- X410 or another X server for full X11 desktop sessions

Check your WSL installation from PowerShell:

```powershell
wsl --version
wsl --status
wsl -l -v
```

---

## 📥 AlmaLinux for WSL

This repository:

**https://github.com/vinberg88/almalinux**

The project will continue to grow as more desktop environments are installed, tested and documented.

---

## 🌍 More Linux + WSL desktop projects

I am building similar desktop projects for several Linux distributions.

### GitHub

**https://github.com/vinberg88**

### openSUSE desktop experiments

**https://github.com/vinberg88/opensuse**

More distributions, launchers and desktop guides will be added during **2026**.

---

## 🧪 Project philosophy

The goal is not simply to turn WSL into a traditional virtual machine.

The goal is to explore how far modern Linux desktops can be pushed inside WSL while keeping useful Windows integration:

- Windows + Linux side by side
- Linux `systemd`
- WSLg audio
- X11 / X410
- Wayland experiments
- Desktop launch scripts
- Reproducible configurations

Some desktops work almost perfectly.

Others require a little Linux magic. 🪄🐧

---

## ⭐ Support the project

If these WSL experiments, scripts or desktop guides are useful, consider giving the repository a **⭐ Star**.

---

<div align="center">

### AlmaLinux + WSL2 + Linux Desktops

**Built and tested by Mattias Vinberg — Sweden Stockholm 🇸🇪**

[GitHub](https://github.com/vinberg88)

<br>

<img width="1200" alt="AlmaLinux 10 on WSL footer" src="https://github.com/user-attachments/assets/05086396-f630-4e15-944a-eacd98dfc2b7" />

<br>

**2026**

</div>
