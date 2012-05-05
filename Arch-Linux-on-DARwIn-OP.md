### NOTE: This will destroy all data on the DARwIn-OP

Download the [Arch Linux Core Installation Media](http://www.archlinux.org/download/).  This installation was performed using the [August, 2011 Release](https://wiki.archlinux.org/index.php/DeveloperWiki:2011.08.19)

* Put the [installation media on a USB stick](https://wiki.archlinux.org/index.php/USB_Installation_Media)

* Boot the DARwIn-OP from the LiveUSB
  * You can use the automatic partitioning tool if you like.  This was our configuration, using the manual tool:

`[<-- 50MB; Filesystem: ext4; Mountpoint: /boot-->][<-- 200MB swap -->][<-- Remaining Space; Filesystem: ext4; Mountpoint: / -->]`

* In addition to the default package set for core, choose base-dev as well as base. Select these packages:
  * netcfg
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

* Add a [New User](https://wiki.archlinux.org/index.php/Users_and_Groups#User_management)
  * useradd -m -g users -G wheel darwin
  * passwd darwin
  * exit
  * login as darwin

* [Setup Networking](https://wiki.archlinux.org/index.php/Network)
  * sudo nano /etc/rc.local
  * Set up networking with these lines:
eth0="eth0 192.168.123.1 netmask 255.255.255.0 broadcast 192.168.123.255"
INTERFACES=(eth0,wlan0)
WIRELESS_INTERFACE="wlan0"

gateway="default gw 191.168.0.1"
ROUTES=(!gateway)

* Perform a system upgrade to get all the latest and greatest software.  [Important Note](http://www.archlinux.org/news/initscripts-update-manual-intervention-required/)
  * sudo rm /etc/profile.d/locale.sh
  * sudo pacman -Syu

Supporting Programs
===================
* Install [yaourt](http://archlinux.fr/yaourt-en#get_it) for easier package management and access to more packages

* Add [SSH](https://wiki.archlinux.org/index.php/Secure_Shell) for connecting to the robot
  * sudo pacman -Syu > To update pacman to see the latest packages
  * yaourt -S openssh
  * Ensure [X11 forwarding](https://wiki.archlinux.org/index.php/SSH#X11_Forwarding) works so that guvcview works over ssh.
    * Copy ~/.Xauthority to /root/ so you can run sudo guvcview
    * Other Resources: [A Blog](http://linuxtechres.blogspot.com/2010/09/x-windows-port-forwarding-with-sudo-and.html), [Gentoo Wiki](http://en.gentoo-wiki.com/wiki/X-Forwarding)

* Camera debugging
  * yaourt -S guvcview
  * yaourt -S  ttf-dejavu

* Screen Sessions
  * yaourt -S screen

* [Button press shutdown](https://wiki.archlinux.org/index.php/Acpid)
  * yaourt -S acpid

* [UNSUPPORTED] VNC support is unsupported, but you may [investigate it](https://wiki.archlinux.org/index.php/Virtual_Network_Computing)
  * We had some success with tigervnc: yaourt -S tigervnc

UPennalizers Codebase
=====================
* Install the necessary libraries
  * yaourt -S boost espeak
  * yaourt -S lua
* For faster code executing with less debugging information, install [luajit](http://luajit.org/)
  * yaourt -S luajit
* You can just install luajit, too
  * cd /usr/include
  * sudo ln -s luajit-2.0 lua
  * cd /usr/bin
  * sudo ln -s luajit lua

* Add darwin to the uucp group (for ttyUSB0 access)
  * gpasswd -a darwin uucp

* [Edit the hostname](https://wiki.archlinux.org/index.php/Configuring_Network#Set_the_hostname_) to be the robot's name (betty, felix, linus, lucy, scarface, jiminy, etc.)
  * in /etc/rc.conf
  * in /etc/hosts

* Download and install the latest code base
  * If you wish to track the latest code with GIT, see the section on Code Management and skip this section
  * wget https://github.com/UPenn-RoboCup/UPennalizers/zipball/master -O upenn_open_source.zip
  * unzip upenn_open_source.zip
  * cd UPenn-RoboCup-UPennalizers*/Lib
  * make setup_op
  
* Make code run on startup
  * edit /etc/rc.local per the instructions in the Player/startup.sh file

Robotis Codebase
================
* Right now, there is no full download of the code, excepting SVN.  Acquire the code as directed in Code Management


Code Management on the Robot
============================
* To track UPenn's code
  * Install git: yaourt -S git
  * If you have commit privledges: git clone git@github.com:UPenn-RoboCup/UPennalizers.git
  * Else: git clone git://github.com/UPenn-RoboCup/UPennalizers.git

* To track robotis' code:
  * Install subversion: yaourt -S subversion
  * svn co https://darwinop.svn.sourceforge.net/svnroot/darwinop darwinop

Tweaks
======
* [Filesystem properties in /etc/fstab](https://wiki.archlinux.org/index.php/Fstab#atime_options)
  * Also, in fstab option, do errors=continue if having troubles with Clock not keeping time and pass set to zero
* [Decrease the timeout for GRUB to boot faster](https://wiki.archlinux.org/index.php/GRUB#Configuration)
* USB bug fixes
  * [Execute on CM730 Reconnect](https://wiki.archlinux.org/index.php/Execute_on_usb_insert)
  * [FTDI Mapping](http://answers.ros.org/question/9097/how-can-i-get-a-unique-device-path-for-my)

`udevadm info -a -p $(udevadm info -q path -n ttyUSB0) | egrep -i "ATTRS{serial}|ATTRS{idVendor}|ATTRS{idProduct}" -m 3`
Put the below in the /etc/udev/rules.d/52-ftdi.rules file
`SUBSYSTEMS=="usb", KERNEL=="ttyUSB[0-9]*", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="A8005iMK", SYMLINK+="cm730"
`

TODO
====
Try [Awesome](https://wiki.archlinux.org/index.php/Awesome) with lua

Notes
===========================
1. [ifconfig is no longer used](http://www.archlinux.org/news/deprecation-of-net-tools/)
2. [The fitpc2 has problems with rebooting](https://bugs.archlinux.org/task/24747), [Kernel Bugzilla](https://bugzilla.kernel.org/show_bug.cgi?id=37712)
3. [Upgrade issues](http://www.archlinux.org/news/filesystem-upgrade-manual-intervention-required/)
4. [Upgrade issues](http://www.archlinux.org/news/initscripts-update-manual-intervention-required/)