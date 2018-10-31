# Writing service script for Spiru
## Into : /lib/systemd/system 

     [Unit]
      Description=TamataSpiru
      After=multi-user.target

      [Service]
      Type=idle
      ExecStart=/usr/bin/node /home/pirate/code/systools/save_data.js

      [Install]
      WantedBy=multi-user.target

## Declare service  
      sudo systemctl enable tamata_spiru.service  

## Start service  
      sudo systemctl start tamata_spiru.service  