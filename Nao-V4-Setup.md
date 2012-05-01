under construction...



In order to run the code on the Nao robot there are a few dependencies that must be installed first. 

Unfortunately, due to the way the Nao OS is setup, installing external packages can be tedious. We have provided some scripts to help facilitate the process. This page will go over what these scripts are actually doing and how to use them.


## Flash the USB Stick

Follow the instructions from Aldebaran for flashing the Nao OS onto the robot
1. Download the [Nao OS Robocup Image](http://users.aldebaran-robotics.com/) from Aldebaran. This release has been tested for version 1.10.52 of the Nao OS. You may also find the Nao SDK and the Nao Cross Compiler tools on the "Nao Documentation and Software" CD-ROM provided from Aldebaran.

2. Use the `$NaoqiSDK/bin/flash_usbstck` utility provided by Aldebaran to copy the image to the USB stick.

3. Place the USB stick back into the robot and boot the robot. After it has booted completely shut down the robot and remove the USB stick. (This is done to allow the dual partition system that Aldebaran uses to be setup correctly before we install our software.)

_NOTE:_ You should already have the `NaoqiSDK` and `NaoqiCTC` enviornment variables [[setup | Setup Development Workstation]] on your development computer.

## Install Script

In the `UPennalizers/Install` directory there is a script called _install_nao.sh_. This is a shell script that should work for any Unix based OS. To execute it:
```shell
cd UPennalizers/Install
./install_nao.sh <path/to/usb/root/partition> <path/to/usb/user/partition>
```

The Nao OS is installed on the USB stick in two separate partitions. The _root_ partition that contains the system files and the _user_ partition that contains the home directories for the users. `<path/to/usb/root/partition>` and `<path/to/usb/user/partition>` refer to these partitions respectively.

__IMPORTANT:__ Make sure you _Safely Remove_ the drive.

### The script is performing the following actions:

1. Creates the `/usr/local` directory in the _root_ partition.
1. Copies the contents of `UPennalizers/Install/dependencies/usr/local` into the new `/usr/local` directory. Including but not limited to:
    * Pre-compiled Lua executable and library files
    * [espeak](http://espeak.sourceforge.net/) executable.
1. Copies the contents of `UPennalizers/Install/dependencies/etc` into the `/etc` directory of the _root_ partition. Including but not limited to:
    * Example `/etc/network/interfaces` configurations
    * Startup script for the UPennalizers code to `/etc/rc5.d`
    * Default _ssh_ configuration files
    * Example `wpa_supplicant.conf`
1. Copies the remaining contents to `UPennalizers/Install/dependencies/usr` to the _root_ partitions `/usr` directory. Including but not limited to:
    * The [screen](http://www.gnu.org/s/screen/) executables
    * A number of pre-compiled libraries (for Lua, X11, espeak and more)
    * The `share` directory contents for espeak and X11
1. Finally, the option to remove `connman` and `naopathe` from automatically starting on boot.
    * _connman_ is a network configuration program installed by Aldebaran. We recommend doing this and to configure network configuration through the `/etc/network/interfaces` file as shown [[here | Networking]].
    * _naopathe_ is the webpage interface provided by Aldebaran. We have found this to take up a lot of the robots CPU resources and recommend removing it from automatically starting.


## Nao Wrists

The Nao get-up routines will only work if the wrists are taped in the correct way.

Tape the wrists so that the seams on the forearm and hand match up, with the palms facing inwards. 

 

<p align="center">
<img width="405px" width="228px" src="http://www.seas.upenn.edu/~robocup/files/taped_wrists_side.jpg"/>
<img width="405px" width="228px" src="http://www.seas.upenn.edu/~robocup/files/taped_wrists_top.jpg"/>
<br>When taped, the Nao wrists should look like this (the pictures were taken while all joints were zeroed).
</p>

## Networking

You may also need to setup the network configuration for your Nao. We recommend following the instructions [[here | Networking]] for configuring the network interfaces. However, Nao V4 has different commands to setup network.

### Ethernet / Wired Network
Edit `/etc/conf.d/net` and add following lines

```shell
# wired static IP
config_eth0="192.168.0.109 netmask 255.255.255.0"
#routes_eth0="default via 192.168.0.1"
```

For Dynamics IP, use `config_eth0="dhcp"` instead.

Save file and use `/etc/init.d/net.eth0 start|restart|stop` to start, restart or stop eth0 interface

### Wireless Interface
Same in `/etc/conf.d/net`, always use WPA and dhcp as default

```shell
modules="wpa_supplicant"
wpa_supplicant_wlan0="dhcp"
```

Name Static IP and router to overwrite dhcp
```shell
config_wlan0="96.69.123.109 netmask 255.255.255.0"
routes_wlan0="default via 96.69.123.1"
```

And set wireless ssid in `/etc/wpa_supplicant/wpa_supplicant.conf` for NONE password WIFI

```shell
ctrl_interface=/var/run/wpa_supplicant
ctrl_interface_group=0
ap_scan=1

network={
        ssid="NETWORK-NAME"
        key_mgmt=NONE
}
```

For WPA2, use 
```shell
network={
  ssid="NETWORK NAME"
  key_mgmt=WPA-PSK
  psk="PASSKEY"
}
```

Save file and use `/etc/init.d/net.wlan0 start|restart|stop` to start, restart or stop wlan0 interface

