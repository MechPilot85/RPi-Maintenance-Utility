# Raspberry Pi Maintenance Utility

The Raspberry Pi Maintenance Utility (hereafter referred to as "the utility") is a free desktop app that checks the health of one or more Raspberry Pis and runs routine maintenance on them. It reduces the need to type commands into a terminal.

**[Download the latest version for Windows and Raspberry Pi OS](../../releases/latest)**

**Mac:** [version 2.3.45](../../releases/tag/v2.3.45) is the latest finished version. A [pre-release of the next version (2.5.6-rc)](../../releases/tag/v2.5.6-rc) is available for testing, and the finished version is planned for January 2027.

## Features

* **Setup:** Finds the Raspberry Pis on the home network, or lets each one be added manually.
* **Health checks:** Reports on temperature, memory, storage, drive speed, operating system, desktop, remote desktop programs, and internet connection. The results can be exported as a PDF or CSV (spreadsheet) file.
* **Maintenance:** Installs system updates, removes leftover software, and reboots, with live graphs for each Raspberry Pi.
* **DNS software:** Checks common self-hosted DNS (Domain Name System) software, such as Pi-Hole, AdGuard Home, Blocky, and Unbound. The utility can also update Pi-Hole and AdGuard Home, and refresh the Pi-Hole and Blocky blocklists.
* **Automatic updates:** Sets up a Raspberry Pi to install its own updates on a schedule.
* **Backups:** Saves a copy of the utility's settings and logs, and restores it when needed.

The utility asks before rebooting a Raspberry Pi, and never stores usernames or passwords.

The utility checks GitHub for a newer version at most every 12 hours. It sends nothing about the computer or the Raspberry Pis, and never installs an update by itself.

## Which File to Download

| Computer | Version | File | Instructions |
|---|---|---|---|
| Windows 10 (version 1809 or later) or Windows 11 | [2.5.7](../../releases/tag/v2.5.7) | `RPi.Maintenance.Utility.Setup.exe` | `README.Windows.txt` |
| Raspberry Pi OS (64-bit) with the desktop | [2.5.7](../../releases/tag/v2.5.7) | `rpi-maintenance-utility-installer.sh` | `README.Raspberry.Pi.OS.txt` |
| Raspberry Pi OS (64-bit), installed from a terminal | [2.5.7](../../releases/tag/v2.5.7) | `rpi-maintenance-utility.deb` | `README.Raspberry.Pi.OS.txt` |
| Mac with an Apple chip (M1 or later), macOS 12 or later | [2.3.45](../../releases/tag/v2.3.45) | `RPi.Maintenance.Utility.Mac.Apple.Silicon.zip` | `README.Mac.txt` |
| Mac with an Intel processor, macOS 12 or later | [2.3.45](../../releases/tag/v2.3.45) | `RPi.Maintenance.Utility.Mac.Intel.zip` | `README.Mac.txt` |

The [Mac pre-release (2.5.6-rc)](../../releases/tag/v2.5.6-rc) uses the same file names as version 2.3.45. It has not been tested on a Mac.

GitHub replaces the spaces and parentheses in file names with periods. The instructions use the original names (e.g. "RPi Maintenance Utility Setup.exe"), but the files are the same.

## Returning to an Earlier Version

[Version 2.3.45](../../releases/tag/v2.3.45) stays available for Windows, Mac, and Raspberry Pi OS until the finished Mac version is released. To return to it, uninstall the newer version first, and select Keep for the settings and logs. Then install version 2.3.45. On a Mac, drag the newer version to the Trash instead of uninstalling it.

## Before Installing

* Windows and macOS show a security warning the first time, because the utility is not signed with a paid developer certificate. The instructions explain how to continue.
* The Windows version needs .NET 10 or .NET 11, a free component from Microsoft. The installer checks for both, and shows how to install .NET 10 if neither is found.
* Each Raspberry Pi needs SSH (Secure Shell, used for remote sign-in) turned on.

## Support

The utility is a finished personal project, shared as-is and without any warranty. No support is offered, and future updates are not guaranteed.

## Credits

Created by Digz, built together with Claude Code.

Additional code reviews by GitHub Copilot and Google Gemini.

Raspberry Pi is a trademark of Raspberry Pi Ltd. This project is not affiliated with or endorsed by Raspberry Pi Ltd.
