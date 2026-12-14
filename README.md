# Raspberry Pi Maintenance Utility

The Raspberry Pi Maintenance Utility (hereafter referred to as "the utility") is a free desktop app that checks the health of one or more Raspberry Pis and runs routine maintenance on them. It reduces the need to type commands into a terminal.

**[Download the latest version](../../releases/latest)**

## Features

* **Setup:** Finds the Raspberry Pis on the home network, or lets each one be added manually.
* **Health checks:** Reports on temperature, memory, storage, drive speed, operating system, and internet connection. The results can be exported as a PDF or CSV (spreadsheet) file.
* **Maintenance:** Installs system updates, removes leftover software, and reboots, with live graphs for each Raspberry Pi.
* **DNS software:** Checks common self-hosted DNS (Domain Name System) software, such as Pi-Hole, AdGuard Home, Blocky, and Unbound. The utility can also update Pi-Hole and AdGuard Home, and refresh the Pi-Hole and Blocky blocklists.
* **Automatic updates:** Sets up a Raspberry Pi to install its own updates on a schedule.

The utility asks before rebooting a Raspberry Pi, and never stores usernames or passwords.

The utility checks GitHub for a newer version at most every 12 hours. It sends nothing about the computer or the Raspberry Pis, and never installs an update by itself.

## Which File to Download

| Computer | File | Instructions |
|---|---|---|
| Windows 10 (version 1809 or later) or Windows 11 | `RPi.Maintenance.Utility.Setup.exe` | `README.Windows.txt` |
| Mac with an Apple chip (M1 or later), macOS 12 or later | `RPi.Maintenance.Utility.Mac.Apple.Silicon.zip` | `README.Mac.txt` |
| Mac with an Intel processor, macOS 12 or later | `RPi.Maintenance.Utility.Mac.Intel.zip` | `README.Mac.txt` |
| Raspberry Pi OS (64-bit) with the desktop | `rpi-maintenance-utility-installer.sh` | `README.Raspberry.Pi.OS.txt` |
| Raspberry Pi OS (64-bit), installed from a terminal | `rpi-maintenance-utility.deb` | `README.Raspberry.Pi.OS.txt` |

GitHub replaces the spaces and parentheses in file names with periods. The instructions use the original names (e.g. "RPi Maintenance Utility Setup.exe"), but the files are the same.

## Before Installing

* Windows and macOS show a security warning the first time, because the utility is not signed with a paid developer certificate. The instructions explain how to continue.
* The Windows version needs .NET 10, a free component from Microsoft. The installer checks for .NET 10 and shows how to install it if it is missing.
* Each Raspberry Pi needs SSH (Secure Shell, used for remote sign-in) turned on.

## Support

The utility is a finished personal project, shared as-is and without any warranty. No support is offered, and future updates are not guaranteed.

## Credits

Created by Digz, built together with Claude Code.

Additional code reviews by GitHub Copilot and Google Gemini.

Raspberry Pi is a trademark of Raspberry Pi Ltd. This project is not affiliated with or endorsed by Raspberry Pi Ltd.
