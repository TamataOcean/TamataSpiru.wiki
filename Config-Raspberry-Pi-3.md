# Install Raspbian from SD card & Image push
Getting image onto : [Raspbian Repo](https://www.raspberrypi.org/downloads/)   

# Config Minimum with raspi-config
>     sudo raspi_config
### activate vnc & ssh
### config resolution screen for vnc

# Wifi Access Point Configuration for Raspberry Pi 3   
Excellent soft to make Router, AP & Security administration : <https://github.com/billz/raspap-webgui>

>      wget -q https://git.io/voEUQ -O /tmp/raspap && bash /tmp/raspap  
to configure, take a look on : <https://github.com/billz/raspap-webgui#quick-installer>
to stop & start AP : 
>      sudo service hostapd stop
>      sudo service hostapd start
>     
**Important** : If your are not connecting any USBEthernet/wifi adapter, wlan0 corresponding of embedded Wifi card. Else ( if you are using "usb antenna", wlan0 is for "antenna" & wlan1 for embedded wifi card... to set default wlan0 for embedded wifi ( NOT TESTED )
Is it possible to set wlan{number} for wireless card by MAC address ( _ifconfig_ to see them) . 

Create a new script:
>      sudo nano /etc/init.d/mac.sh

Paste into this script (settign your MAC address as required) ...
#! /bin/sh
ifconfig eth1 down hw ether 00:00:00:00:00:00
ifconfig eth1 up 

Make it executable: 
>      sudo chmod +x /etc/init.d/mac.sh
Then run: 
>      sudo update-rc.d /etc/init.d/mac.sh defaults

MAC address can be reached by ifconfig command.

[Process explained here](https://raspberrypi.stackexchange.com/a/23979) 

# Install TamataSpiru Scripts
### Make Specific directory from /home/pi
>     mkdir node
>     mkdir node/tamataspiru  
>     cd /home/pi/node/tamataspiru

### Git initialization
>     git init
### Getting package 
>     git pull https://github.com/TamataOcean/TamataSpiru.git master

### Configuring DataSend frequency
#### Editing crontab to programme every / ? min collecting data  
>     crontab -e  
>     */1 * * * * /home/pi/node/tamataspiru/systools/crontabDataOut.sh >> /home/pi/node/tamataspiru/systools/logDataOut.txt
>     0 */1 * * * ntpdate pool.ntp.org
___
# Install NODEJS / NPM
#### NodeJs ( Version = )  
>     curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -  
>     sudo apt install nodejs 

## Note for Node version 12.13.1, pb with Serialport librarie, issue correct with [this process](https://github.com/serialport/node-serialport/issues/1910#issuecomment-524949720)
  
#### NPM Package Install 'V.O.O1'
If problem with proxy config
>     npm config set registry http://registry.npmjs.org/ --global

Install Npm Packages : 
>     npm install winston
>     npm install winston-logrotate
>     npm install mqtt
>     npm install i2c
>     npm install lodash
>     npm install raspicam
___
# MOSQUITTO Server & Client Install
>     
     sudo apt-get install mosquitto
     wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
     sudo apt-key add mosquitto-repo.gpg.key
     cd /etc/apt/sources.list.d/
     sudo wget http://repo.mosquitto.org/debian/mosquitto-wheezy.list
     sudo -i 
     apt-get update 
     apt-get install mosquitto 
     apt-get install mosquitto-clients
___
# Configuring Ntp Service, client & server
All procedure describe [here](http://raspberrypi.tomasgreno.cz/ntp-client-and-server.html)

### Install Ntp
>    sudo apt-get install ntp

### Config
>    sudo vi /etc/ntp.conf  

Update file with : 

>    server europe.pool.ntp.org  
>    restrict 10.3.141.0 mask 255.255.0.0  
>    broadcast 10.3.141.255  

### Restart Service
>    sudo service ntp restart  

 

___
# Save SD Card
>     
### PUSH ( Sav SD Card to Img ): 
    dd if=/dev/sdb of=TamataRaspiModel_V1.img

### PULL ( Install Img onto a SD Card Important, VERIFY that /dev/sdc or sdb is the good SD device) :
to verify : ls /dev/sd + TAB before insert SD card / and after plugin SD Card. ls /dev/sd + TAB and you will see the device appearing.

    sudo dd bs=4M if=2017-11-29-raspbian-stretch.img of=/dev/sdc status=progress conv=fsync

___
   
Interresting command : 
- set the date
>     date MMDDHHmmAA

- lsusb : Get Usb interface connected, result :  
>     USB Wifi Antenna    : Bus 001 Device 012: ID 2001:3d04 D-Link Corp. 
>     Raspberry Wifi Card : Bus 001 Device 009: ID 0424:ec00 Standard Microsystems Corp. SMSC9512/9514 Fast Ethernet Adapter 
- Getting up wlan0 / wlan1 / eth0 
>     ifup 
- Getting down wlan0 / wlan1 / eth0 
>     ifdown
- Getting update from /etc/network/interfaces config  
>     sudo service dhcpcd restart
- Getting update from /etc/dnsmasq.conf 
>     sudo service dnsmasq restart
- Launch Access Point service   
>     sudo hostapd /etc/hostapd/hostapd.conf
  
Issue ( if getting error message "RTNETLINK answers: Operation not possible due to RF-kill" )
>     rfkill list all - Getting status from Wifi Access 
>     0: phy0: Wireless LAN
>         Soft blocked: yes
>         Hard blocked: no
>     2: hci0: Bluetooth
>         Soft blocked: no
>         Hard blocked: no
>     3: phy2: Wireless LAN
>         Soft blocked: yes
>         Hard blocked: no  
 To unblock them 
>     sudo rfkill unblock all
	
## Install DHCP / AccessPoint / Routing app.
>     
    sudo apt-get install hostapd iptables dnsmasq

## Configure Hostapd programme ( In charge of mounting Local Access Point ) 
### hostpad : 
>   sudo vi /etc/hostapd/hostapd.conf  
    
    # Interface name 'wlan0 = Raspberry Wifi card / wlan1 = Usb device connected / eth0 = Ethernet raspberry port'
    interface=wlan0
    driver=nl80211
    ctrl_interface=/var/run/hostapd
    ctrl_interface_group=0
    beacon_int=100
    # TO CONFIGURE : SSID Name
    ssid=YourSSID
    # Use the 2.4GHz band
    hw_mode=g
    channel=1
    # Accept all MAC addresses
    macaddr_acl=0
    # Use WPA authentication
    auth_algs=1
    # Require clients to know the network name
    ignore_broadcast_ssid=0
    wpa=2
    # Use a pre-shared key ( by using /etc/wpa_supplicant/wpa_supplicant.conf )
    wpa_key_mgmt=WPA-PSK
    # TO CONFIGURE : passwoard for local wifi network
    wpa_passphrase=yourpassword
    # Use AES, instead of TKIP
    rsn_pairwise=CCMP   
    ## Rapberry Pi 3 specific to on board WLAN/WiFi
    ieee80211n=1 # 802.11n support (Raspberry Pi 3)


## Config IpTable & Nat routing. Routing table configuration to route TCP packet from local (wlan1) to internet network (wlan0). __Note__ : Embedded Wifi adapter will get wlan0 interface if no usb wifi card is pluged.
  
### Maj sysctl files to enable ip forwarding 
>     sudo vim /etc/sysctl.conf
    net.ipv4.ip_forward=1
    sudo sh –c “echo 1 > /proc/sys/net/ipv4/ip_forward” 

### Writing on iptables ( Wlan0 connected to Internet(usb key) / Wlan1 Local Lan(RaspiWifi)) 
>     sudo iptables -t nat -A POSTROUTING -o wlan1 -j MASQUERADE 
>     sudo iptables -A FORWARD -i wlan0 -o wlan1 -m state --state RELATED,ESTABLISHED -j ACCEPT 
>     sudo iptables -A FORWARD -i wlan1 -o wlan0 -j ACCEPT
>     sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"

### Wlan0 AP Local network - Wlan1 Internet Access 
>     sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE 
>     sudo iptables -A FORWARD -i wlan1 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT 
>     sudo iptables -A FORWARD -i wlan0 -o wlan1 -j ACCEPT


- Getting iptables Info
>     sudo iptables -t nat -S
>     - P PREROUTING ACCEPT 
>     - P INPUT ACCEPT
>     - P OUTPUT ACCEPT
>     - P POSTROUTING ACCEPT
>     - A POSTROUTING -o wlan1 -j MASQUERADE

- Getting status from iptable routing, should see :   
>     sudo iptables -S 
>     -P INPUT ACCEPT
>     -P FORWARD ACCEPT
>     -P OUTPUT ACCEPT
>     -A FORWARD -i wlan1 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
>     -A FORWARD -i wlan0 -o wlan1 -j ACCEPT  

### Saving Config iptables 
>     sudo apt-get install iptables-persistent
( if you change, to update saving : 
>     iptables-persistent save


## Configuring dnsmasq for local IP allocation
### dnsmasq : sudo nano /etc/dnsmasq.conf
Using Wlan0 to manage Local Wifi network. You can use eth0 / wlan1 instead.
>     
    interface=wlan0
    listen-address=10.10.0.1
    bind-interfaces
    server=8.8.8.8
    # Never forward plain names (without a dot or domain part)
    domain-needed
    bogus-priv
    dhcp-range=10.10.0.2,10.10.0.5,255.255.255.0,12h
    # Send an empty WPAD option. This may be REQUIRED to get windows 7 to behave. (  )[Process explained here](https://www.pi-point.co.uk/documentation/)
    #dhcp-option=252,"\n"

## Define Network Static IP
>      
### sudo vi /etc/network/interfaces
    iface eth0 inet static
    address 172.16.10.125
    netmask 255.255.0.0
    gateway 172.16.0.1

    ###################
    # Local AP CONFIG #
    ###################
    allow-hotplug wlan0
    iface wlan0 inet static

    address 10.3.141.1
    netmask 255.255.255.0
    network 10.3.0.0
    broadcast 10.3.0.255
    
    ######################
    # Internet Wifi Conf #
    ######################
    allow-hotplug wlan1
    iface wlan1 inet dhcp
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

## Define wpa_supplicant password ( mode op [here](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) )
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf 
>     network={
>     ssid="testing"
>     psk="testingPassword"
>     }

# Local Saved Data with MongoDB 
### Install mongoDB : [Procedure Here](http://andyfelong.com/2016/01/mongodb-3-0-9-binaries-for-raspberry-pi-2-jessie/)
( config Ok with Raspbian Stretch nov 2017 )
when using "mongo" from terminal, error message : 
"BadValue Invalid or no user locale set. Please ensure LANG and/or LC_* environment variables are set correctly"
To correct : 
>    echo "export LC_ALL=C" >> ~/.bashrc

### Reboot Raspberry + Launch Service :
>     
    sudo service dnsmasq start
    sudo service hostapd start

## Launch service & Access Point Network
    sudo service dhcpcd restart
    sudo ifdown wlan0; sudo ifup wlan0
    sudo hostapd /etc/hostapd/hostapd.conf

## Low Consume performance 
### Disable HDMI 
Edit /etc/rc.local and add the following lines above exit 0: 
    /usr/bin/tvservice -o

### ShutOff Leds  ( echo 1 to activate ) 
The line below is used to turn off the power LED 
    sudo sh -c 'echo 0 > /sys/class/leds/led1/brightness'

The line below is used to turn off the action LED 
    sudo sh -c 'echo 0 > /sys/class/leds/led0/brightness'
    

Adding service 

https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/

Create Service File onto
sudo vi /lib/systemd/system/sample.service

Add following text

Add in the following text :

 [Unit]
 Description=My Sample Service
 After=multi-user.target
 [Service]
 Type=idle
 ExecStart=/usr/bin/node /home/pirate/code/systools/save_data.js

 [Install]
 WantedBy=multi-user.target

sudo systemctl daemon-reload
sudo systemctl enable sample.service
