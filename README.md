# Atari Plus Custom Update Tools for Windows

This is the public binary releases repository for the custom Atari+ firmware update tools for Windows.  These tools are Windows ports of macOS and Linux versions previously released:

[Atari+ Firmware Update Tool for macOS](https://github.com/lightsixer/Atari-Plus-Update-Tools-for-macOS)

[Atari+ Firmware Update Tool for Linux](https://github.com/lightsixer/Atari-Plus-Update-Tools-for-Linux)

This software allow users to update their Atari+ game consoles with the latest firmware.  This software is designed to install identical firmware to that provided by the official Windows update tools while also preserving and migrating any user save data (High Score Cart, SaveKey) during the update procedure.  These save data and other features will still need to be re-enabled in the service menu after the update.

You can read this software's license terms [HERE](https://github.com/lightsixer/Atari-Plus-Update-Tools-for-Windows/tree/main?tab=License-1-ov-file)

**DISCLAIMER:** *This software is considered beta and is experimental.  While effort has been made to ensure the software is reasonably correct, robust and responsive, it may still contain bugs or may not be fully hardened for all unanticipated issues and failures.  You assume some risk using this software to update your Atari+ console, including potential data loss or an inoperable console device.*

This software supports Windows 10 and Windows 11.  It requires UCRT and support on older versions of Windows is untested.

Windows requires a driver, and no drivers are provided.  The Dumper portion of the update will used the built-in Windows HID driver.  For the main system/emulator update, this software is designed to be compatible with the official Atari/WinUSB driver.  So if you have ever successfully used the "official" Windows firmware tool on your machine then you likely have a working driver already.  This software is also designed to work with the older Rockchip driver (installed via Rockchip Driver Assistant utility).  It has been tested with version 5.12.  You could also install a WinUSB driver via Zadig, but this has not been tested.


---

*Images and text Copyright &copy; 2026 by lightsixer.*

*Atari&reg; and the Atari logo are trademarks of Atari Interactive, Inc.*

*Pac-Man&reg; and the Pac-Man logo are trademarks of Bandai Namco Entertainment Inc.*

*All other trademarks are the property of their respective owners.*
