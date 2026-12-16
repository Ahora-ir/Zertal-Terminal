⚡ ZERTAL TERMINAL

<p align="center">
  <img src="https://img.shields.io/badge/VERSION-V1.1.0-00D9FF?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/RELEASE_YEAR-2026-7B61FF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PLATFORM-TERMUX-00C853?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/SHELL-FISH-FF8C00?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-ACTIVE-00C853?style=for-the-badge" />
</p><h3 align="center">
  A Different Terminal Experience.
</h3><p align="center">
  <b>Not just a shell. It's your own terminal identity.</b>
</p>---

◈ INTRODUCTION

ZERTAL TERMINAL is a customized terminal environment designed specifically for Termux, built to transform the ordinary command-line experience into a cleaner, more distinctive, and personalized workspace.

Powered by Fish Shell, ZERTAL introduces a custom terminal identity through its dedicated ASCII branding, colored command prompt, and real-time system information.

The project focuses on combining visual identity with practical functionality — bringing essential device information directly into your terminal without unnecessary complexity.

Every time you open Termux, ZERTAL is there.

Your environment. Your workflow. Your identity.

---

◈ CORE FEATURES

FEATURE| DESCRIPTION
⚡ Custom Branding| Dedicated ZERTAL ASCII logo displayed at startup.
🎨 Colored Prompt| A customized command prompt with a distinctive appearance.
🕒 Live Clock| Displays the current time directly in the terminal.
🔋 Battery Monitor| Shows battery percentage when Termux:API support is available.
🧠 Memory Monitor| Displays used and total system memory.
💾 Storage Monitor| Provides information about used and total storage.
🐚 Fish Shell| Uses Fish as the customized command-line environment.
🚀 Auto Startup| Automatically launches the customized shell when a new Termux session starts.
🪶 Lightweight Design| Built with shell scripts and standard Termux utilities.

---

◈ VISUAL IDENTITY

ZERTAL TERMINAL is designed around a simple idea:

A terminal should be more than a place to execute commands.

Its custom startup banner, personalized prompt, and system information create a recognizable environment while keeping the terminal practical for everyday use.

- Minimal and recognizable interface.
- Dedicated ZERTAL visual identity.
- Organized terminal information.
- No unnecessary graphical overhead.

---

◈ SYSTEM REQUIREMENTS

Before installation, make sure your environment meets the following requirements:

- Android device.
- Termux installed and working.
- Active internet connection during installation.
- Git, Fish, Curl, Coreutils, and Procps packages.
- Termux:API companion application for battery information (optional).

«[!IMPORTANT]
This project is designed for Termux. It is not a standalone Android application, Linux distribution, or graphical terminal emulator.»

---

◈ INSTALLATION

Installation is straightforward. Run the following commands in Termux in the given order.

01 — Update Termux

pkg update -y && pkg upgrade -y

02 — Install dependencies

pkg install -y git curl fish coreutils procps

03 — Clone the repository

git clone https://github.com/Ahora-ir/Zertal-Terminal.git

04 — Enter the project directory

cd Zertal-Terminal

05 — Execute the installer

bash install.sh

06 — Restart Termux

Close Termux completely and open it again.

<details>
<summary><b>⚙️ Installation Notes</b></summary>- Follow the installation steps in order.
- Do not close Termux while the installation is running.
- Battery information may require the separate Termux:API Android application.
- If Fish does not start automatically, check the shell startup configuration and installation output.

</details>---

◈ HOW IT WORKS

ZERTAL TERMINAL uses a small collection of shell scripts to configure the terminal environment.

"install.sh"

The installation script prepares the required environment, configures Fish, and applies the terminal startup settings.

"zertal_terminal.fish"

The Fish configuration contains the terminal's visual identity and customized prompt behavior.

Startup Process

When a new Termux session starts, the configured shell environment launches Fish and displays the ZERTAL interface.

---

◈ PROJECT STRUCTURE

Zertal-Terminal/
│
├── install.sh
│
├── zertal_terminal.fish
│
└── README.md

FILE| PURPOSE
"install.sh"| Installation and environment configuration.
"zertal_terminal.fish"| Custom Fish terminal interface and prompt.
"README.md"| Project documentation.

---

◈ TROUBLESHOOTING

<details>
<summary><b>Git clone fails</b></summary>Check your internet connection and try cloning the repository again.

</details><details>
<summary><b>Battery percentage is not displayed</b></summary>Make sure Termux:API support is available and the companion Android application is installed.

</details><details>
<summary><b>Fish does not start automatically</b></summary>Check whether the installation completed successfully and verify the Bash startup configuration.

</details><details>
<summary><b>System information is missing</b></summary>Check that the required Termux packages were installed correctly and that the corresponding system commands are available.

</details>---

◈ PROJECT INFORMATION

PROPERTY| VALUE
Project| ZERTAL TERMINAL
Version| V1.1.0
Release Year| 2026
Platform| Android / Termux
Shell Environment| Fish Shell
Project Type| Terminal Customization
Developer| AHURA
Organization| ZERTAL

---

◈ PROJECT LINKS

<p align="center">
  <a href="https://github.com/Ahora-ir/Zertal-Terminal">
    <img src="https://img.shields.io/badge/GITHUB-SOURCE_CODE-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://github.com/Ahora-ir">
    <img src="https://img.shields.io/badge/DEVELOPER-AHORA--IR-24292F?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p><p align="center">
  <a href="https://t.me/Zertal_ir">
    <img src="https://img.shields.io/badge/TELEGRAM-@Zertal__ir-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  </a>
  <a href="https://rubika.ir/Zertal_ir">
    <img src="https://img.shields.io/badge/RUBIKA-@Zertal__ir-00AEEF?style=for-the-badge" />
  </a>
</p>---

◈ DEVELOPER

<p align="center">
  <b>AHURA</b>
  <br>
  Founder of ZERTAL
  <br><br>
  <code>DESIGNED WITH PURPOSE. BUILT WITH IDENTITY.</code>
</p>---

<p align="center">
  <b>ZERTAL TERMINAL</b>
  <br>
  <i>Your terminal. Your style. Your identity.</i>
  <br><br>
  <b>© 2026 ZERTAL — ALL RIGHTS RESERVED.</b>
  <br>
  🇮🇷 پاینده باد ایران
</p>
