this command start device discoverable
```
subprocess.call(['sudo', 'hciconfig', 'hci0', 'piscan'])
```

changing raspberry name use this

```
sudo nano /etc/machine-info
```
add this 

```
PRETTY_HOSTNAME=device-name
```