# Install InfluxDB on Raspi 4 ( Buster ) : [Source here](https://computingforgeeks.com/install-influxdb-on-debian-10-buster-linux/)
#### Add InfluxDB APT repository.
     sudo apt update
     sudo apt install -y gnupg2 curl wget
     wget -qO- https://repos.influxdata.com/influxdb.key | sudo apt-key add -
     echo "deb https://repos.influxdata.com/debian bullseye stable" | sudo tee /etc/apt/sources.list.d/influxdb.list

#### Once the repository is added, install InfluxDB on Debian 10 (Buster) Linux:
     sudo apt update
     sudo apt install -y influxdb

InfluxDB default configuration file is located under /etc/influxdb/influxdb.conf. Most sections are commented out, you can modify it to your liking and restart influxdb service after.

#### Start and enable the service to start on boot up.

     sudo systemctl enable --now influxdb

# InfluxDB database
Procedure used on Raspberry pi3 ( Stretch ) : [Install InfluxDB](https://www.circuits.dk/install-grafana-influxdb-raspberry/)  

### Install   
[ procedure ](https://projetsdiy.fr/tutoriel-influxdb-installation-configuration-macos/)
>     echo "deb https://repos.influxdata.com/debian jessie stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
>     sudo apt-get update
>     sudo apt-get install influxdb

### Launch  
>      sudo service influxdb start

### Config  
>      influxd -config /etc/influxdb/influxdb.conf
>      echo $INFLUXDB_CONFIG_PATH /etc/influxdb/influxdb.conf
>      influxd
>      sudo vi /etc/influxdb/influxdb.conf

### Test  
>      influx

### First Database creation ( launch once into influx )  
>      CREATE DATABASE dataspiru 

By launching Influx, should appear :

Connected to http://localhost:8086 version 1.4.2 
InfluxDB shell version: 1.4.2 
>  
## Usefull Command Prompt 
[Query Doc Influx](https://docs.influxdata.com/influxdb/v0.8/api/query_language/)
#### Select last 5 documents from a Serie 
>      use 'database name'
>      SELECT * FROM sensor GROUP BY * ORDER BY DESC LIMIT 5 
>  
#### delete documents from a Serie 
>      DELETE FROM `NAME_VIEW`
>      delete from sensor where TempMC=-127

#### Backup database 
edit 
>     /etc/influxdb/influxdb.conf
>     uncomment the bind-address configuration setting on the remote node.
>     Update the bind-address value to <remote-node-IP>:8088
>     Provide the IP address and port to the -host parameter when you run commands.
Example
>     $ influxd backup -portable -database mydatabase -host <remote-node-IP>:8088 /tmp/mysnapshot

#### Restore database 
To restore only the database (the database must not exist):
>.    influxd restore -portable -db dataname path-to-backup


# Grafana - viewing InfluxDB Data ( 120 Mo ) 
### Install on Raspi4 ( Buster )
     echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
     wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
     sudo apt-get update
     sudo apt-get upgrade
     sudo apt-get install apt-transport-https
     sudo apt-get install grafana
     sudo update-rc.d grafana defaults

     sudo systemctl daemon-reload
     sudo systemctl enable grafana.service
     sudo systemctl start grafana-server

### Install 
>      curl https://bintray.com/user/downloadSubjectPublicKey?username=bintray | sudo apt-key add -
>      echo "deb https://dl.bintray.com/fg2it/deb stretch main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
>      `sudo apt-get update
>      sudo apt-get install grafana 

	Reading package lists... Done 
	Building dependency tree        
	Reading state information... Done 
	The following NEW packages will be installed: 
	  grafana 
	0 upgraded, 1 newly installed, 0 to remove and 3 not upgraded. 
	Need to get 43.1 MB of archives. 
	After this operation, 112 MB of additional disk space will be used. 
	Get:1 https://dl.bintray.com/fg2it/deb stretch/main armhf grafana armhf 4.6.3 [43.1 MB] 
	Fetched 43.1 MB in 3min 51s (186 kB/s)                                                                                                  
	Selecting previously unselected package grafana.
	(Reading database ... 128887 files and directories currently installed.)
	Preparing to unpack .../grafana_4.6.3_armhf.deb ...
	Unpacking grafana (4.6.3) ...
	Processing triggers for systemd (232-25+deb9u1) ...
	Setting up grafana (4.6.3) ...
	Adding system user `grafana' (UID 118) ...
	Adding new user `grafana' (UID 118) with group `grafana' ...
	Not creating home directory `/usr/share/grafana'.
	
	### NOT starting on installation, please execute the following statements to configure grafana to start automatically using systemd
	 sudo /bin/systemctl daemon-reload
	 sudo /bin/systemctl enable grafana-server
	
	### You can start grafana-server by executing
	 sudo /bin/systemctl start grafana-server
	Processing triggers for systemd (232-25+deb9u1) ...


### Config 

 
### Testing  
 

