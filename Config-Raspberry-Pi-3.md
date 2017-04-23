#Install Script

### /home/pi/node/tamataspiru/systools
#### Editing crontab to programme every / ? min collecting data  
>     crontab -e  
>     */1 * * * * /home/pi/node/tamataspiru/systools/tamataSpiruCronTab.sh >> /home/pi/node/tamataspiru/systools/log.txt

# Install NODEJS / NPM
#### NodeJs ( Version = )  
>     curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -  
>     sudo apt install nodejs  
#### NPM Package Install 'V.O.O1'
>     npm install i2c
>     npm install lodash
>     npm install raspicam

# MOSQUITTO Server & Client Install
## Install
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
## To test - Run  Mosquitto on start-up
     vi /etc/init/mosquitto.conf
     
     description "Mosquitto MQTT broker"
     start on net-device-up
     respawn
     exec /usr/sbin/mosquitto -c /etc/mosquitto/mosquitto.conf

# Define Network Static IP
>      
### sudo vi /etc/network/interfaces
    iface eth0 inet static
    address 172.16.10.125
    netmask 255.255.0.0
    gateway 172.16.0.1
To get routing on gateway
>      
### sudo route default gw 192.168.1.1

# Save SD Card
>     
### PUSH ( Sav SD Card to Img ): 
    dd if=/dev/sdb of=TamataRaspiModel_V1.img
### PULL ( Install Img onto a SD Card ) : 
    dd if=TamataRaspiModel_V1.img of=/dev/sdb


# Wifi Access Point Configuration for Raspberry Pi 3    
>     
[Process explained here](http://hardware-libre.fr/2014/02/raspberry-pi-creer-un-point-dacces-wifi/)    
>     
    sudo apt-get install hostapd iptables dnsmasq
    lsusb ( check version of wifi controller )

### hostpad : sudo nano /etc/hostapd/hostapd.conf
>     
    # This is the name of the WiFi interface we configured above
    interface=wlan0

    # This is the name of the network
    ssid=SSID_NAME
    #driver=nl80211
    hw_mode=g
    channel=6
    macaddr_acl=0
    auth_algs=1
    ignore_broadcast_ssid=0
    wpa=2
    wpa_key_mgmt=WPA-PSK
    wpa_passphrase=password
    rsn_pairwise=CCMP

###dnsmasq : sudo nano /etc/dnsmasq.conf
>     
    interface=wlan0
    dhcp-range=172.16.10.1, 172.16.10.12,255.255.0.0,12h

###iptables : sudo nano /etc/sysctl.conf
>     
    net.ipv4.ip_forward=1  

#### Terminal :
>     sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
>     sudo iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
>     sudo iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT
>     sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"

###Network Interface : sudo vi /etc/network/interfaces
>     
    allow-hotplug eth0
    iface eth0 inet static
    address 172.16.10.135
    netmask 255.255.0.0
    gateway 172.16.0.1

    allow-hotplug wlan0
    iface wlan0 inet manual
    #    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

###Reboot Raspberry + Launch Service :
>     
    sudo service dnsmasq start
    sudo service hostapd start

###wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
>     
    sudo service dhcpcd restart
    sudo ifdown wlan0; sudo ifup wlan0
    nano /etc/hostapd/hostapd.conf

###Check Test : 
    sudo /usr/sbin/hostapd /etc/hostapd/hostapd.conf
***