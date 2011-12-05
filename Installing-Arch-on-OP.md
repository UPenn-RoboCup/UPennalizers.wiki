* In addition to the default package set for core, select these packages:
  * wireless_tools
  * pacman-mirrorlist
  * sudo
  * NOT:
  * ppp
  * lvm2

* After copying files:
    * Choose the Virginia Tech mirror in mirror-list
    * Set root password

* Reboot doesn't work for some kernels, so just shutdown

* Add a new user: (Arch Wiki)[https://wiki.archlinux.org/index.php/Users_and_Groups#User_management]
  * useradd -m -g users -G wheel darwin
  * passwd darwin