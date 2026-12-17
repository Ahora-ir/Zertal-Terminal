<div align="center">

# ⚡ ZERTAL TERMINAL

### A distinctive terminal environment for Android.

**Transform your ordinary Termux session into a personalized command-line workspace.**

<br>

[![Version](https://img.shields.io/badge/VERSION-V1.1.0-7C3AED?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ahora-ir/Zertal-Terminal)
[![Release Year](https://img.shields.io/badge/RELEASE_YEAR-2026-2563EB?style=for-the-badge)](https://github.com/Ahora-ir/Zertal-Terminal)
[![Platform](https://img.shields.io/badge/PLATFORM-ANDROID%20%7C%20TERMUX-16A34A?style=for-the-badge&logo=android&logoColor=white)](https://termux.dev/)
[![Shell](https://img.shields.io/badge/SHELL-FISH-0891B2?style=for-the-badge)](https://fishshell.com/)

<br>

[![Telegram](https://img.shields.io/badge/TELEGRAM-@Zertal__ir-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Zertal_ir)
[![Rubika](https://img.shields.io/badge/RUBIKA-@Zertal__ir-0EA5E9?style=flat-square)](https://rubika.ir/Zertal_ir)
[![GitHub](https://img.shields.io/badge/GITHUB-Ahora--ir-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Ahora-ir)

</div>

---

## ◈ 01 — PROJECT OVERVIEW

<p align="center">
  <img src="./assets/terminal-preview.jpg" width="700" alt="ZERTAL TERMINAL Preview">
</p>

**ZERTAL TERMINAL** is a customized Android terminal environment developed to bring a more distinctive, informative, and personalized experience to **Termux**.

Built around **Fish Shell**, ZERTAL combines a custom terminal identity with useful device information and an automatically launched shell environment. It is designed for users who spend time in the command line and want their terminal to feel organized, recognizable, and ready whenever they open Termux.

Instead of presenting a standard shell session, ZERTAL introduces its own visual identity through a custom startup banner, a colored prompt, and system information such as time, battery status, memory, and storage.

The project follows a simple philosophy:

> **A terminal is not only a place to run commands. It is your workspace. Give it an identity.**

ZERTAL is intentionally focused on the terminal experience. It does not attempt to replace Termux or turn the command line into a heavy graphical application. It customizes the environment that is already available on your Android device.

---

## ◈ 02 — DESIGN PHILOSOPHY

ZERTAL TERMINAL is built around three main ideas:

| PRINCIPLE | PURPOSE |
|:--|:--|
| **Identity** | A recognizable terminal appearance with dedicated ZERTAL branding. |
| **Information** | Useful device and system details presented directly in the terminal. |
| **Simplicity** | A lightweight shell-based setup that works within the Termux environment. |

The result is a terminal setup that aims to be visually distinctive without getting in the way of everyday command-line work.

---

## ◈ 03 — FEATURES & CAPABILITIES

### 🎨 Custom Terminal Identity

- Dedicated ZERTAL startup banner.
- Custom terminal presentation.
- Colored command prompt.
- A consistent visual style across terminal sessions.

### 🖥️ Device & System Information

- Current time display.
- Battery information, when Termux:API is available.
- Memory usage information.
- Storage usage information.

### ⚙️ Shell Environment

- Fish Shell integration.
- Dedicated Fish configuration file.
- Automatic startup through the Termux Bash startup configuration.
- A setup designed to launch the ZERTAL environment when a new interactive Termux session starts.

### 🪶 Lightweight Architecture

- Shell-based customization.
- Uses the existing Termux environment.
- No separate graphical application is required.
- Designed to keep the terminal experience direct and practical.

> [!NOTE]
> The availability and accuracy of individual system details depend on the Android version, installed Termux utilities, permissions, and Termux:API support where applicable.

---

## ◈ 04 — VISUAL PREVIEW

<div align="center">

<!--
Add a screenshot to your repository, for example:
assets/preview.jpg

Then remove the comment markers around the image below.

<img src="assets/preview.jpg" width="900" alt="ZERTAL TERMINAL preview">
-->

**ZERTAL TERMINAL — A personalized command-line experience.**

</div>

---

## ◈ 05 — REQUIREMENTS

Before installation, make sure you have:

| REQUIREMENT | DETAILS |
|:--|:--|
| **Device** | Android device |
| **Terminal** | Termux |
| **Connection** | Internet access during setup |
| **Shell** | Fish Shell |
| **Package manager** | Termux `pkg` |
| **Optional integration** | Termux:API for battery information |

### Recommended preparation

- Use a current, working installation of Termux.
- Make sure Termux can access the internet.
- Keep enough free storage for packages and project files.
- If you already have a customized `~/.bashrc`, consider making a backup before enabling automatic startup.

> [!IMPORTANT]
> ZERTAL TERMINAL is designed for **Termux on Android**. It is a shell customization project, not a standalone Android application, a Linux distribution, or a replacement for Termux.

---

## ◈ 06 — INSTALLATION & SETUP

Follow the commands in order. Each command is provided separately so you can copy and execute it in Termux.

### STEP 01 — Update Termux

Refresh the package lists and upgrade installed packages.

```bash
pkg update -y && pkg upgrade -y
```

### STEP 02 — Install required packages

Install Fish Shell and the utilities used during setup.

```bash
pkg install -y fish curl git bash
```

### STEP 03 — Download ZERTAL TERMINAL

Clone the official repository.

```bash
git clone https://github.com/Ahora-ir/Zertal-Terminal.git
```

### STEP 04 — Enter the project directory

Move into the downloaded project folder.

```bash
cd Zertal-Terminal
```

### STEP 05 — Run the installer

Start the ZERTAL installation script.

```bash
bash install.sh
```

### STEP 06 — Enable automatic startup

Add the ZERTAL startup configuration to the Termux Bash startup file.

```bash
grep -q 'ZERTAL_AUTO_START' ~/.bashrc 2>/dev/null || printf '\n# ZERTAL_AUTO_START\nif [ -t 0 ] && [ -z "$ZERTAL_STARTED" ]; then\n  export ZERTAL_STARTED=1\n  exec "$PREFIX/bin/fish" --init-command "source '\''$HOME/.config/fish/zertal_terminal.fish'\''"\nfi\n' >> ~/.bashrc
```

### STEP 07 — Restart Termux

Close the current Termux session and open Termux again.

If the setup completed successfully and the configuration file exists at the expected location, the ZERTAL Fish environment should launch automatically.

> [!IMPORTANT]
> The automatic-startup command expects the Fish configuration at:
>
> `~/.config/fish/zertal_terminal.fish`
>
> The installer must place the configuration at that exact location for automatic startup to work.

> [!TIP]
> Automatic startup is configured once. You should not need to run `bash install.sh` every time you open Termux.

---

## ◈ 07 — HOW AUTOMATIC STARTUP WORKS

ZERTAL uses the Termux Bash startup file to enter its customized Fish environment.

The setup adds a marked section to `~/.bashrc`:

- `ZERTAL_AUTO_START` identifies the startup configuration.
- `-t 0` checks that the shell has an interactive terminal.
- `ZERTAL_STARTED` prevents the startup section from being re-entered within the same shell process.
- `exec` replaces the current Bash process with Fish.
- Fish loads the ZERTAL configuration file from the user's home directory.

This means the startup sequence is designed to work as follows:

```text
Open Termux
    │
    ▼
Bash startup configuration
    │
    ▼
ZERTAL_AUTO_START check
    │
    ▼
Launch Fish Shell
    │
    ▼
Load ZERTAL Fish configuration
    │
    ▼
ZERTAL TERMINAL environment
```

> [!NOTE]
> The automatic startup configuration is separate from the initial installation. The setup command adds the startup entry to `~/.bashrc`; it should not be repeatedly appended as a new block.

---

## ◈ 08 — PROJECT STRUCTURE

The repository contains the core files used by the project:

```text
Zertal-Terminal/
│
├── install.sh
│
├── zertal_terminal.fish
│
└── README.md
```

| FILE | ROLE |
|:--|:--|
| `install.sh` | Installation and environment setup script. |
| `zertal_terminal.fish` | Fish Shell configuration for the ZERTAL terminal environment. |
| `README.md` | Project documentation and setup instructions. |

---

## ◈ 09 — TROUBLESHOOTING

<details>
<summary><b>Fish does not launch after reopening Termux</b></summary>

Check the following:

1. Confirm that Fish is installed:
   ```bash
   command -v fish
   ```
2. Confirm that the configuration file exists:
   ```bash
   ls -l ~/.config/fish/zertal_terminal.fish
   ```
3. Check whether the startup marker exists:
   ```bash
   grep -n 'ZERTAL_AUTO_START' ~/.bashrc
   ```

If the configuration file is missing, automatic startup cannot load it from the expected location.

</details>

<details>
<summary><b>Battery information is not displayed</b></summary>

Battery information may require both the Termux:API package and its compatible Android companion application.

Install the package in Termux if it is not already available:

```bash
pkg install termux-api
```

The Android companion application may also be required. Make sure its version is compatible with your Termux installation.

</details>

<details>
<summary><b>System information is incomplete</b></summary>

Some information depends on Android's available system interfaces and installed command-line utilities.

Update your Termux packages and check that the required commands are available.

</details>

<details>
<summary><b>Automatic startup was added more than once</b></summary>

The provided setup command checks for the `ZERTAL_AUTO_START` marker before appending the startup section. If you manually edited `~/.bashrc`, inspect the file for duplicate blocks before changing anything.

</details>

<details>
<summary><b>Termux opens in the default shell instead of ZERTAL</b></summary>

Check that:

- The startup section is present in `~/.bashrc`.
- The shell is starting interactively.
- The Fish executable exists at `$PREFIX/bin/fish`.
- The ZERTAL Fish configuration exists at the expected path.

</details>

> [!WARNING]
> The startup configuration changes how interactive Bash sessions enter Fish. If you need to restore your previous startup behavior, back up `~/.bashrc` before installation and remove only the ZERTAL startup section when reverting the setup. Do not delete unrelated shell configuration.

---

## ◈ 10 — VERSION INFORMATION

| PROPERTY | VALUE |
|:--|:--|
| Project name | ZERTAL TERMINAL |
| Version | `V1.1.0` |
| Production year | `2026` |
| Platform | Android / Termux |
| Shell environment | Fish Shell |
| Project category | Terminal customization |
| Developer | AHURA |
| Brand | ZERTAL |

---

## ◈ 11 — PROJECT & COMMUNITY

<div align="center">

### Stay connected with ZERTAL.

[![Telegram](https://img.shields.io/badge/TELEGRAM-@Zertal__ir-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Zertal_ir)

[![Rubika](https://img.shields.io/badge/RUBIKA-@Zertal__ir-0EA5E9?style=for-the-badge)](https://rubika.ir/Zertal_ir)

[![GitHub](https://img.shields.io/badge/GITHUB-Ahora--ir-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ahora-ir)

**Repository:** [github.com/Ahora-ir/Zertal-Terminal](https://github.com/Ahora-ir/Zertal-Terminal)

</div>

---

## ◈ 12 — DEVELOPER

<div align="center">

### AHURA

**Founder of ZERTAL**

Building tools, terminal experiences, and software with a focus on identity, simplicity, and functionality.

`ZERTAL | AHURA | IRAN`

</div>

---

<div align="center">

### ZERTAL TERMINAL

**YOUR TERMINAL. YOUR STYLE. YOUR IDENTITY.**

<br>

`DESIGNED WITH PURPOSE. BUILT WITH IDENTITY.`

<br>

© 2026 ZERTAL — All rights reserved.

</div>

##  PROJECT LANGUAGES

[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Ahora-ir&repo=Zertal-Terminal&layout=compact&theme=dark)](https://github.com/Ahora-ir/Zertal-Terminal)
