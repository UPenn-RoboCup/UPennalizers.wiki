* In addition to the default package set for core, select these packages:
  * wireless_tools
  * pacman-mirrorlist
  * sudo
* Deselect these packages:
  * ppp
  * lvm2

* After copying files:
    * Choose the Virginia Tech mirror in mirror-list
    * Set root password

* Reboot doesn't work for some kernels, so just shutdown
  * Login as root
  * visudo
    * Uncomment the line near the end with wheel in it - people in the wheel group can use sudo

* Add a new user: (Arch Wiki)[https://wiki.archlinux.org/index.php/Users_and_Groups#User_management]
  * useradd -m -g users -G wheel darwin
  * passwd darwin
  * exit
  * login as darwin

* Setup the wired ethernet interface (https://wiki.archlinux.org/index.php/Network)
  * sudo nano /etc/rc.local
  * Set up networking with these lines:
`interface=eth0
address=192.168.0.2
netmask=255.255.255.0
gateway=192.168.22.1`

* Grab the internet in order to install packages
  * sudo dhcpcd eth0

* Add SSH so you can connect to the robot (https://wiki.archlinux.org/index.php/Secure_Shell)
  * sudo pacman -Syu > To update pacman to see the latest packages
  * sudo pacman -S openssh

* Install a better network connection manager (https://wiki.archlinux.org/index.php/Netcfg)
  * sudo pacman -S netcfg

* Install [yaourt](http://archlinux.fr/yaourt-en#get_it) for easier package management and access to more packages

Notes
===========================
1. http://www.archlinux.org/news/initscripts-update-manual-intervention-required/

2. http://www.archlinux.org/news/deprecation-of-net-tools/