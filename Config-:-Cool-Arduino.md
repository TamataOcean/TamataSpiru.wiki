# Arduino Config 
get Arduino App : [arduino.cc](https://www.arduino.cc/en/Main/Software)

##Program for Arduino Uno Card 
>   [TamataSpiru_V1.0.ino](https://github.com/TamataOcean/TamataSpiru/blob/master/ARDUINO/TamataSpiru_V1.0.ino)  
ArduinoUno Board is in charge of managing temperature via Temperature Sensors ans Relay to activate Heat. 
ArduinoBoard get Red, Green, Blue data from Spirulina Color


>     

##Program for CoolCo Board
By using CoolCo Board, we get weather information 
- Light information : Visible, UltroViolet, InfraRed
- Temperature External
- Humidity and Moisture
- Atmospheric Pressure

###Arduino Software config 
>   

#### Menu-Tools 
>   --> Prog AVRISP mkII  
>   --> Flash Size 4M  
>   --> Upload Speed : 115200   
>   --> Card Type --> Generic ESP8266 Module   
>    

#### Menu-File --> Preference 
>   --> Carnet de croquis : COOL_Board Folder ( /home/tamata/COOL_Board )    
>   --> URL to get Manage Card : http://arduino.esp8266.com/stable/package_esp8266com_index.json  
>   

### CoolBoard Code 
>   [Cool_TamataSpiru.ino](https://github.com/TamataOcean/TamataSpiru/blob/master/ARDUINO/Cool_TamataSpiru.ino) is connecting to Local Wifi network (more info here __CoolCo Software Design__). Getting datas from weather, sending them in JSON format to Raspberry Broker. Raspberry is in charge to concat Arduino Data and CoolCo Data to send them to the database.

