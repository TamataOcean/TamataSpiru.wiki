## Index.js
>    WebServer in NodeJS, Access with webclient onto http://localhost:8080

    node Index.js

## /config
>    

#### [config.json](https://github.com/TamataOcean/TamataSpiru/blob/master/config/config.json)
>    Main config file to paramater General Info, Alerts, Sensors, Actors

#### [camera.json](https://github.com/TamataOcean/TamataSpiru/blob/master/config/camera.json)
>    Config Raspi Camera

## /lib
>    

#### [tamatasensors.js](https://github.com/TamataOcean/TamataSpiru/blob/master/lib/tamatasensors.js)  
Library in charge of managing Sensors and Relays
>    
   - getTemperature()
   - getRed()
   - getGreen()
   - getBlue()

#### [tamataactors.js](https://github.com/TamataOcean/TamataSpiru/blob/master/lib/tamataactors.js)
Library in charge of managing Relays ( Light, Heat, Bubler )
>    
   
   - setLight(boolean)
   - setBubler(boolean)
   - setHeat(boolean) 

## /systools
Scripts uses peer Crontab app to schedule task and recording data
>    
   - [tamataSpiruCronTab.sh](https://github.com/TamataOcean/TamataSpiru/blob/master/systools/tamataSpiruCronTab.sh) uses peer crontab to get Data from sensors
   - [tamataSpiruTakeSnap.sh](https://github.com/TamataOcean/TamataSpiru/blob/master/systools/tamataSpiruTakeSnap.sh) uses to take a picture with Raspicam

## /views
>    Front-End interface in ejs.
   - [indexW3.ejs](https://github.com/TamataOcean/TamataSpiru/blob/master/views/indexW3.ejs) Main page for TamataSpiru WebApp
   - [dashboard.ejs](https://github.com/TamataOcean/TamataSpiru/blob/master/views/dashboardW3.ejs) Get a view for Kibana Dashboard and Graphics  
   - [schedW3.ejs](https://github.com/TamataOcean/TamataSpiru/blob/master/views/schedW3.ejs) Scheduling tab On/Off for light, heat, bubler
   - [alertsW3.ejs](https://github.com/TamataOcean/TamataSpiru/blob/master/views/alertsW3.ejs) Define Alert Max and Min for Temperature, Light...
   - [remoteW3.ejs](https://github.com/TamataOcean/TamataSpiru/blob/master/views/remoteW3.ejs) Remote acces Tab to Start/Stop actors, take a snapshoot.
