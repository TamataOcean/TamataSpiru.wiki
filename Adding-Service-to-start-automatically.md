# Writing service script for Spiru
## Into : /lib/systemd/system 

     [Unit]
      Description=TamataSpiru
      After=multi-user.target

      [Service]
      WorkingDirectory=/home/pirate/code/systools
      ExecStart=/usr/bin/node save_data.js
      Restart=on-failure

      [Install]
      WantedBy=multi-user.target

## Declare service  
      sudo systemctl enable tamata_spiru.service  

## Start service  
      sudo systemctl start tamata_spiru.service  

## Log Service
      sudo journalctl -u tamata_spiru.service 