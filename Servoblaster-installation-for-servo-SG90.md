### Servoblaster installation
Main repository: https://github.com/richardghirst/PiBits/tree/master/ServoBlaster

Raspbian OS info: 

* Raspbian GNU/Linux 9 (stretch)
* Linux raspberrypi 4.14.79+ #1159 Sun Nov 4 17:28:08 GMT 2018 armv6l GNU/Linux
* gcc version 4.9.3

For Raspberry Pi Zero Wireless with Raspbian stretch, installation was successful on this commit - https://github.com/richardghirst/PiBits/tree/4309bab2cae48600e755452a15c89a7ab3f03dfb
```
git clone https://github.com/richardghirst/PiBits.git
git checkout 4309bab2cae48600e755452a15c89a7ab3f03dfb
cd PiBits/ServoBlaster/user
make
sudo make install
```
Add changes to file `/etc/init.d/servoblaster` add --p1pins=12 to the OPTS:
```
OPTS="--idle-timeout=2000 --p1pins=12"
```
in my case servoblaster is connected to 18 GPIO number then port is P1-12

Source: https://blog.avislab.com/raspberry-pi-pwm_ru/