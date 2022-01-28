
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
sudo systemctl status ant-farm-python-server.service
```

```
sudo systemctl daemon-reload
```
Enable service
```
sudo systemctl enable test.service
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