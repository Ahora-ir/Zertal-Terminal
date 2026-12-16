<div align="center">

# ⚡ ZERTAL TERMINAL

**A personalized terminal environment for Termux.**

[![Version](https://img.shields.io/badge/version-V1.1.0-7C3AED?style=flat-square)](https://github.com/Ahora-ir/Zertal-Terminal)
[![Year](https://img.shields.io/badge/year-2026-2563EB?style=flat-square)](https://github.com/Ahora-ir/Zertal-Terminal)
[![Platform](https://img.shields.io/badge/platform-Termux-16A34A?style=flat-square&logo=android&logoColor=white)](https://termux.dev/)
[![Shell](https://img.shields.io/badge/shell-Fish-0891B2?style=flat-square)](https://fishshell.com/)

</div>

---

## ✦ Overview

**ZERTAL TERMINAL** gives your Termux environment a distinctive identity.

Built around **Fish Shell**, it brings together a custom startup banner, a personalized command prompt, and useful device information in one lightweight terminal setup.

The goal is simple: make the command line feel cleaner, more informative, and unmistakably yours — without turning it into a heavy graphical interface.

## ✦ Features

- **Custom ZERTAL banner** — a recognizable startup identity.
- **Personalized prompt** — a colored command prompt for a cleaner shell experience.
- **Clock display** — current time shown in the terminal.
- **Battery information** — battery status when Termux:API is available.
- **Memory information** — RAM usage details.
- **Storage information** — device storage details.
- **Fish Shell integration** — a customized Fish environment.
- **Automatic startup** — launches the configured shell when a new Termux session starts.

## ✦ Preview

<!-- Add your terminal screenshot to the repository (for example: assets/preview.jpg),
     then replace the path below with its exact filename. -->

<!--
<div align="center">
  <img src="assets/preview.jpg" width="850" alt="ZERTAL TERMINAL preview">
</div>
-->

## ✦ Requirements

- Android with [Termux](https://termux.dev/) installed.
- An internet connection for downloading the project and packages.
- Termux packages required by the installer.
- **Termux:API** and its Android companion app for battery information (optional).

> [!IMPORTANT]
> ZERTAL TERMINAL is a shell customization for Termux. It is not a standalone Android application or a replacement for Termux.

> [!NOTE]
> Battery information depends on Termux:API being installed and available. Other system information depends on the commands and permissions available in your Termux environment.

## ✦ Installation

Run these commands in Termux:

**1. Update packages**
```bash
pkg update -y && pkg upgrade -y
```

**2. Install Git**
```bash
pkg install git -y
```

**3. Clone the repository**
```bash
git clone https://github.com/Ahora-ir/Zertal-Terminal.git
```

**4. Open the project directory**
```bash
cd Zertal-Terminal
```

**5. Run the installer**
```bash
bash install.sh
```

Close and reopen Termux after installation.

> [!TIP]
> If battery details are missing, install the Termux:API package in Termux and the matching Termux:API application on Android.

## ✦ Project Structure

```text
Zertal-Terminal/
├── install.sh
├── zertal_terminal.fish
└── README.md
```

| File | Description |
| --- | --- |
| `install.sh` | Installs and configures the terminal environment. |
| `zertal_terminal.fish` | Contains the customized Fish terminal interface. |
| `README.md` | Project documentation. |

## ✦ Troubleshooting

> [!WARNING]
> The installer changes shell startup configuration. If you have custom Termux startup settings, keep a backup before installing.

- **Fish does not start:** check that the installation completed and that Fish is installed.
- **Battery information is unavailable:** check the Termux:API package and Android companion app.
- **System details are missing:** verify that the required Termux utilities are installed and accessible.

## ✦ Project Details

| Item | Information |
| --- | --- |
| Project | ZERTAL TERMINAL |
| Version | `V1.1.0` |
| Release year | `2026` |
| Platform | Android / Termux |
| Shell | Fish |
| Developer | AHURA |
| Brand | ZERTAL |

## ✦ Connect

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-%40Zertal__ir-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Zertal_ir)
[![Rubika](https://img.shields.io/badge/Rubika-%40Zertal__ir-0EA5E9?style=flat-square)](https://rubika.ir/Zertal_ir)
[![GitHub](https://img.shields.io/badge/GitHub-Ahora--ir-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Ahora-ir)

</div>

---

<div align="center">

**ZERTAL — DESIGNED WITH PURPOSE. BUILT WITH IDENTITY.**

© 2026 ZERTAL · All rights reserved.

</div>
