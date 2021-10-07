## Prerequisites
* See, if Virtualization is activated in BIOS
* See, if Hyper-V is disabled (Windows -> Settings -> Apps -> Programms and Features -> Turn Windows Features on or off)
* [Download VMWare Workstation PRO](https://www.vmware.com/at/products/workstation-pro/workstation-pro-evaluation.html) and install it.
* [Get a free License](fh-ooe.onthehub.com) or [buy one](https://store-us.vmware.com/vmware-workstation-15-5-pro-5222154500.html)
* [Download Ubuntu Desktop 20.04 (focal fossa)](https://releases.ubuntu.com/20.04/)
* Start VMWare Workstation PRO: Help - SofwareUpdates - Search for Updates - Install (use enhanced keyboard driver 10 MB)
* Restart Host if necessary
## Install Ubuntu
* Start VMWare Workstation PRO: File - New Virtual Maschine - Typical
* Installer disc image file: Select the downloaded <path-to>/ubuntu-20.04-desktop-amd64.iso - Next
* Guest OS: Linux - Version: Ubuntu 64-bit - Next
* Name: fhooe-webdev-desktop - Location: <path-to>\Virtual Machines\fhooe-webdev-desktop - Next
* MaxDiscSize: 20 MB - Split into multiple files - Next - Finish
## Configure Ubuntu
* Start VMWare Workstation PRO
* Power on Virtual Maschine: fhooe-webdev-desktop
* Ubuntu - ubuntu - geheim - geheim
* Have a stable network connection. Softwarepackages are downloaded from the internet
* Press Ctrl - Alt to release the mouse cursor
* Install latest updates
* Remove software not needed für classroom lessons (Games, Libre Office, RhythmBox, Videoplayer)
* VM - Install VMWare Tools - are already installed in Ubuntu 20.04
* Take 1st snapshot
## Changing KeyBoard Layout to German
* Activities: Type: Settings - Region&Language - Manage Installed Languages - Install/Remove Languages - Check German - Apply.
* Move German to top of selection - Apply
* Change Format to German, Inputsources to Deutschland, delete Englisch, Restart of Ubuntu will apply Sprache Deutsch (Deutschland)
## Configure Timezone (Optional)
* Aktivitäten: Type: Einstellungen
* Datum&Uhrzeit - Deactivate Zeitzone automatisch ermitteln
* Choose timezone (Zeitzone) Mitteleuropa
* Take 2nd snapshot
## Lock-Screen inactive
* Aktivitäten - Einstellungen - Energie - Energie Sparen - Bildschirm abschalten - Nie
## Configure Terminal
* Open Terminal: Einstellungen 
1. Themenvariante: Hell
2. Unbenannt: Benutzerdefinierte Schrift: Monospace Bold 24
3. Farben: uncheck "Farben von System-Schema verwenden"
4. Schwarz auf Hellgelb
5. Farbpalette: Solarisiert
* Take 3rd snapshot
## Install Webdevelopment Software with installation script
* Open Terminal
* `sudo apt install git`
* `cd Downloads`
* `git clone https://github.com/Digital-Media/fhooe-webdev-desktop.git`
* `cd fhooe-webdev-desktop`
* `chmod a+x *.sh`
* Take 4th snapshot
##
* `./fhooe-webdev-installation.sh`
* Script uses steps of [Dokumentation for xrandr](https://axebase.net/blog/2011/07/27/hinzufuegen-einer-aufloesung-ueber-cvt-und-xrandr/) to set Screen Resolution to 1920x1080 60 (Optimization for YouTube-Streaming)
* Take 5th snapshot
## Install PHPStorm
* Use Jebbrains Toolbox to install latest Release
## Adding to Favorites
* Terminal
* Chrome
* Texteditor
* Jetbrains-Toolbox
* PHPStorm
## Configure Chrome
* Show bookmarks bar
### Add Links to Bookmarkbar 
* GitHub-Link to Digital-Media-Repos
* Moodle E-Learning Hagenberg
* PHPMyAdmin
* "start debug" "stop debug" [Jetbrains BookMarklets](https://www.jetbrains.com/phpstorm/marklets/)
* Take 6th snapshot
### Clean Up
* Chrome - Settings - Delete Browser History completly and add https-certificate again
* Follow Steps in (https://thebackroomtech.com/2017/09/11/reduce-size-virtual-machine-disk-vmware-workstation/)
* delete from /var/log: *.gz, *.0, *.1, *.1.log, ...
* delete all files and directories from $HOME/Downloads expept folder with install scripts
* run `history -c; exit;` in Terminal
* Empty Trash folder
* shutdown virtual machine
* VMWare Workstation PRO Menue: VM - Settings - Harddisk - Defragment and afterwards Compact
* Manage Snapshots: Disable Autoprotect and delete all snapshots except one
* export to OVF
* import: File - open - search for exported OVF.
* zip directory, upload zip to OneDrive and share link.
* If you don't use your virtual machine on a daily basis power it off instead of suspending it to save disc space.






