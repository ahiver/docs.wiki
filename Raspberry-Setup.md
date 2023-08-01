User Raspberry Pi Imager for preparing bootable sd card with Ubuntu

Ubuntu 20.04.5 LTS (64-bit)

# System Utils

`sudo apt install iwconfig`

`sudo apt install ip`

`sudo apt install ifconfig`

`sudo apt-get install htop`

Enable eth0

`sido ifconfig eth0 up`

Ask for ip from server using dhcp

`dhclient eth0 -v` 

Configure eth0 permanently

`cd /etc/netplan`

`sudo nano 50-cloud-init.yaml`

```
      ethernets:
        renderer: networkd
        eth0:
            dhcp4: true``
```

`sudo netplan apply`
