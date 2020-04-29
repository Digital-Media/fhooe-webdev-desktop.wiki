## Prerequisites
* [Download VMWare Workstation PRO](https://www.vmware.com/at/products/workstation-pro/workstation-pro-evaluation.html) and install it.
* [Get a License](fh-ooe.onthehub.com)
* [Download Lubuntu Desktop 20.04 (focal fossa)](https://lubuntu.me/downloads/)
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
## Configure Chromium
* Show bookmarks bar
### Add Links to Bookmarkbar 
* GitHub-Link to Digital-Media-Repos
* Moodle E-Learning Hagenberg
## Configure Terminal and Keyboard
* Open Terminal: Preferences - Theme Variant: Light
                               Unnamed: Custom Font: Monospace Bold 24
                                        Colors: uncheck "Use colors from system theme"
                                                Black on light yellow
                                                Solarized
`sudo dpkg-reconfigure keyboard-configuration`





