Il y a un DHCP sur le réseau ?
Si oui :
> auto lo  
> iface lo inet loopback  
> auto eth0  
> allow-hotplug eth0  
> iface eth0 inet dhcp  


/etc/nsswitch.conf

/etc/resolv.conf

/etc/network/interfaces  
     auto lo  
     iface lo inet loopback  
     auto eth0  
     allow-hotplug eth0  
     iface eth0 inet static  
     address 192.168.1.88  
     netmask 255.255.255.0  
     gateway 192.168.1.1  
     allow-hotplug wlan0  
     iface wlan0 inet dhcp  
     wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf  
     iface default inet dhcp  


>  dig www.google.fr  

