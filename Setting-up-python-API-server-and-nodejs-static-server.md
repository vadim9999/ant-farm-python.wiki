
```
 sudo nano /etc/systemd/system/ant-farm-python-server.service
```

```
[Unit]
Description=Python server (API) for Ant Farm
After=multi-user.target

[Service]
Environment=PYTHONUNBUFFERED=1
Type=simple
Restart=no
ExecStart=/usr/bin/python3.7 /home/pi/ant-farm-python/setup.py
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=ant-farm-python-server

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
```
Enable service
```
sudo systemctl enable ant-farm-python-server.service
```
Checking status and start
```
sudo systemctl status ant-farm-python-server.service
sudo systemctl start ant-farm-python-server.service
```

Setting up for writing logs

```
sudo nano /etc/rsyslog.d/ant-farm-python-server.conf
```

```
if $programname == 'ant-farm-python-server' then /var/log/ant-farm-python-server.log
& stop
```

`ls -alth /var/log/syslog`

`sudo chown root:adm /var/log/ant-farm-python-server.log`

```
journalctl -u service-name.service
log messages for the current boot:
journalctl -u service-name.service -b
```


***


### Setting up nodejs server

```
 sudo nano /etc/systemd/system/ant-farm-nodejs-server.service
```

```
[Unit]
Description=Ant Farm nodejs server
After=multi-user.target

[Service]
Type=simple
Restart=no
ExecStart=/usr/local/bin/node /home/pi/ant-farm-nodejs/server.js

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
```
Enable service
```
sudo systemctl enable ant-farm-nodejs-server.service
```
Checking status and start
```
sudo systemctl status ant-farm-nodejs-server.service
sudo systemctl start ant-farm-nodejs-server.service
```

