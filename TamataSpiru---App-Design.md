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
   - __tamataSpiruCronTab.sh__ uses peer crontab to get Data from sensors
   - __tamataSpiruTakeSnap.sh__ uses to take a picture with Raspicam

## /views
>    Front-End interface in ejs.