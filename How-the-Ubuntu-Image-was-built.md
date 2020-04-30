## Prerequisites
* [Download VMWare Workstation PRO](https://www.vmware.com/at/products/workstation-pro/workstation-pro-evaluation.html) and install it.
* [Get a License](fh-ooe.onthehub.com)
* [Download Ubuntu Desktop 20.04 (focal fossa)](https://releases.ubuntu.com/20.04/)
* Start VMWare Workstation PRO: Help - SofwareUpdates - Search for Updates - Install (use enhanced keyboard driver 10 MB)
* Restart Host if necessary
## Install Lubuntu
* Start VMWare Workstation PRO: File - New Virtual Maschine - Typical
* Installer disc image file: Select the downloaded <path-to>/ubuntu-20.04-desktop-amd64.iso - Next
* Guest OS: Linux - Version: Ubuntu 64-bit - Next
* Name: fhooe-lubuntu-webdev - Location: <path-to>\Virtual Machines\fhooe-ubuntu-webdev - Next
* MaxDiscSize: 20 MB - Split into multiple files - Next - Finish
## Configure Lubuntu
* Start VMWare Workstation PRO
* Power on Virtual Maschine: fhooe-lubuntu-webdev
* Ubuntu - ubuntu - geheim - geheim
* Have a stable network connection. Softwarepackages are downloaded from the internet
* Press Ctrl - Alt to release the mouse cursor
* Install latest updates
* Remove software not needed für classroom lessons (Games, Libre Office, RhythmBox, Videoplayer)
* Install Chromium Browser and add Chromium Browser and Terminal to Favorites
* VM - Install VMWare Tools - are already installed in Ubuntu 20.04
* Take first snapshot
## Changing KeyBoard Layout to German
* Activities: Type: Settings - Region&Language - Manage Installed Languages - Install/Remove Languages - Check German - Apply.
* Move German to top of selection - Apply
* Change Format to German, Inputsources to Deutschland, delete Englisch, Restart of Ubuntu will apply Sprache Deutsch (Deutschland)
## Configure Timezone
* Aktivitäten: Type: Einstellungen
* Datum&Uhrzeit - Deactivate Zeitzone automatisch ermitteln
* Zeitzone für Mitteleuropa auswählen
* Take second snapshot
## Lock-Screen inactive
* Aktivitäten - Einstellungen - Energie - Energie Sparen - Bildschirm abschalten - Nie
## Configure Terminal
* Open Terminal: Einstellungen 
1. Themenvariante: Hell
2. Unbenannt: Benutzerdefinierte Schrift: Monospace Bold 24
3. Farben: uncheck "Farben von System-Schema verwenden"
4. Schwarz auf Hellgelb
5. Farbpalette: Solarisiert
* Take third snapshot
## Configure Screen Resolution 1920x1080 for YouTube Screencasts
* `xrandr --newmode "1920x1080"  173.00  1920 2048 2248 2576  1080 1083 1088 1120 -hsync +vsync`
* `xrandr --addmode Virtual1 1920x1080`
* `xrandr --output Virtual1 --mode 1920x1080`
* take 4th snapshot
## Install Webdevelopment Software
* Open Terminal
* `sudo apt install git`
* `cd Downloads`
* `git clone https://github.com/Digital-Media/fhooe-ubuntu-webdev.git`
* `cd fhooe-ubuntu-webdev`
* `chmod a+x fhooe-webdev-installation.sh`
* Take 5th snapshot
##
* `./fhooe-webdev-installation.sh`
## Configure Chromium
* Show bookmarks bar
### Add Links to Bookmarkbar 
* GitHub-Link to Digital-Media-Repos
* Moodle E-Learning Hagenberg






