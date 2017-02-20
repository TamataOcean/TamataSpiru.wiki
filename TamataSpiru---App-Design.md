#Installation
>    

#Architecture
>    
## Index.js
WebServer in NodeJS

    node Index.js

Access with webclient onto http://localhost:8080


## Config
>    

#### config.json
>    
Main config file to paramater 
- General information
- Alert 
- Sensors
- Actors

#### camera.json
>    
- Config Raspi Camera

## Lib
>    

### ./lib/tamatasensors.js
>      
   Library in charge of managing Sensors and Relays
   - getTemperature()
   - getRed()
   - getGreen()
   - getBlue()

### ./lib/tamataactors.js
>    
   Library in charge of managing Relays ( Light, Heat, Bubler )
   - setLight(boolean)
   - setBubler(boolean)
   - setHeat(boolean) 

## systools
>    Scripts uses peer Crontab app to schedule task and recording data
   - tamataSpiruCronTab.sh uses peer crontab to get Data from sensors
   - tamataSpiruTakeSnap.sh uses to take a picture with Raspicam

## views
>    Front-End interface in ejs.