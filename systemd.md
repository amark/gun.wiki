[@BIOS](https://discord.com/channels/612645357850984470/612645357850984473/869312437868969984) mentioned this for his RasPi setup:

```
(venv) pi@chia1:~/gundb/gun $ cat /etc/systemd/system/gun.service
[Unit]
Description=GunDB Relay Peer

[Service]
User=pi
Group=pi
WorkingDirectory=/home/pi/gundb/gun
ExecStart=/usr/bin/npm start

[Install]
WantedBy=multi-user.target
```