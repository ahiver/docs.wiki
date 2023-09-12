# Hardware

- Arducam OV7251
- Raspberry Compute Module 4
- Raspberry CM Carrier Nano A
- 32 Gb SD card

# Setup

Use Raspberry Pi Imager to prepare bootable sd card with Ubuntu

Ubuntu 20.04.5 LTS (64-bit)

## Switch off unattended updates

```
sudo systemctl stop unattended-upgrades
sudo systemctl disable unattended-upgrades
sudo apt-get purge unattended-upgrades
```

## Update/Upgrade packages, not needed?

```
sudo apt update
sudo apt upgrade
sudo apt autoremove
sudo reboot
```

## System Utils
```
sudo apt install iwconfig
sudo apt install ip
sudo apt install ifconfig
sudo apt-get install htop
```

## Install our project dependencies
```
cd ~
mkdir bees
cd bees
git clone https://github.com/ahiver/scripts.git
```

```
cd scripts
yes | ./robot_install_ubuntu.bash
```
select ROS install type:

   3. ROS-Base: (Bare Bones) ROS packaging, build, and communication libraries. No GUI tools.
    
It includes:
- ROS
- Mavros
- Open VINS
- ov7251 camera support
- mavproxy
- utils: ifconfig, iwconfig, ip, inxi, uvcdynctrl
- services to start evertything on load



`cd scripts`

add `source <path to robot.env.bash>` to ~/.bashrc

## Configure eth0 and wifi access point

Enable eth0

`sudo ifconfig eth0 up`

Ask for ip from server using dhcp

`dhclient eth0 -v` 

Update netplan configuration (wlan0 - builtin, wlan1 - external wifi module)

```
sudo apt-get install NewtorkManager
cd /etc/netplan`
sudo nano 50-cloud-init.yaml`
```

```
network:
    version: 2
    wifis:
        renderer: NetworkManager
        wlan0:
            access-points:
                bee:
                    password: "wifionbee"
                    mode: ap
            dhcp4: true
            addresses: [192.168.11.1/24]
            optional: true
    ethernets:
        renderer: networkd
        eth0:
            dhcp4: true
            optional: true

```

Generate config for NetworkManager

`sudo netplan generate`

Apply netplan configuration

`sudo netplan apply`


## Enable link to FCU through GPIO

FC.R3 <->  PIN 08: GPIO14(TXD0, UART) yellow

FC.T3 <-> PIN 10: GPIO15 (RXD0, UART) green

G <-> PIN 14 black

Ardupilot:

SERIAL3_PROTOCOL = 2 (MavLink 2)
SERIAL3_BAUD = 921

sudo nano /boot/firmware/config.txt

## enable gpio uart
enable_uart=1
## disable bluetooth, it conflicts with uart on raspberry
dtoverlay=pi3-disable-bt

Disable onboard Bluetooth devices.

$ echo "dtoverlay=disable-bt" | sudo tee -a /boot/config.txt

Disable systemd service that initializes Bluetooth Modems connected by UART.

$ sudo systemctl disable hciuart
Reboot Raspberry Pi device.

$ sudo reboot
Ensure that Bluetooth devices are not available.

$ hcitool dev


dtoverlay=uart4

Use uart4


![Screenshot 2023-08-06 10:55:05](https://github.com/ahiver/docs/assets/132704936/0fa213ba-47bd-4be9-a19e-b8a9a379d517)

## Set IMU stream reate to 300 HZ

`rosrun mavros mavsys rate --stream-id 1 300`

## Enable camera device overlay

sudo nano /boot/firmware/config.txt

dtoverlay=ov7251