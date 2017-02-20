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

#Define Network Static IP
>      
###sudo vi /etc/network/interfaces
    iface eth0 inet static
    address 172.16.10.125
    netmask 255.255.0.0
    gateway 172.16.0.1

#Save SD Card
>     
###PUSH ( Sav SD Card to Img ): 
    dd if=/dev/sdb of=TamataRaspiModel_V1.img
###PULL ( Install Img onto a SD Card ) : 
    dd if=TamataRaspiModel_V1.img of=/dev/sdb


#Wifi Access Point Configuration for Raspberry Pi 3    
>     
[Process explained here](http://hardware-libre.fr/2014/02/raspberry-pi-creer-un-point-dacces-wifi/)    
>     
    sudo apt-get install hostapd iptables dnsmasq
    lsusb ( check version of wifi controller )

### hostpad : sudo nano /etc/hostapd/hostapd.conf
>     
	# This is the name of the WiFi interface we configured above
	interface=wlan0
	# Use the nl80211 driver with the brcmfmac driver
	driver=nl80211
	# This is the name of the network
	ssid=YOURSSID
	# Use the 2.4GHz band
	hw_mode=g
	# Use channel 6
	channel=6
	# Enable 802.11n
	ieee80211n=1
	# Enable WMM
	wmm_enabled=1
	# Enable 40MHz channels with 20ns guard interval
	ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]
	# Accept all MAC addresses
	macaddr_acl=0
	# Use WPA authentication
	auth_algs=1
	# Require clients to know the network name
	ignore_broadcast_ssid=0
	# Use WPA2
	wpa=2
	# Use a pre-shared key
	wpa_key_mgmt=WPA-PSK
	# The network passphrase
	wpa_passphrase=YOURPASSWORD
	# Use AES, instead of TKIP
	rsn_pairwise=CCMP

###dnsmasq : sudo nano /etc/dnsmasq.conf
>     
    interface=wlan1
    dhcp-range=192.168.200.100,192.168.200.200,255.255.255.0,12h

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
    auto eth0
    iface eth0 inet dhcp
    pre-up wpa_supplicant -B w -D wext -i eth0 -c /etc/wpa.conf
    post-down killall -q wpa_supplicant
    allow-hotplug wlan0
    iface wlan0 inet static
    address 192.168.200.1
    netmask 255.255.255.0
    network 192.168.200.0
    broadcast 192.168.200.255
    up iptables-restore < /etc/iptables.ipv4.nat

###Reboot Raspberry + Launch Service :
>     
    sudo service dnsmasq start
    sudo service hostapd start

#### --------- Not Working... So.. !!!
>     
###sudo nano /etc/dhcpcd.conf 
>     
    denyinterfaces wlan0


###sudo nano /etc/network/interfaces
>     
    allow-hotplug wlan0  
    iface wlan0 inet static  
    address 172.24.1.1
    netmask 255.255.255.0
    network 172.24.1.0
    broadcast 172.24.1.255

###wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
>     
    sudo service dhcpcd restart
    sudo ifdown wlan0; sudo ifup wlan0
    nano /etc/hostapd/hostapd.conf

###Check Test : 
    sudo /usr/sbin/hostapd /etc/hostapd/hostapd.conf
***