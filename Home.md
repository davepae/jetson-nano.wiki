Welcome to the jetson-nano wiki!

Changes to Jetpack 4.4.1:

* Set wifi for all users. Allows the wifi to connect without user login to desktop.
* Disable wlan0 power_save. Change wifi.powersave = 3 to 2.

   `cd /etc/NetworkManager/conf.d/`
  
   `sudo nano default-wifi-powersave-on.conf`

* libjasper-dev needs to be compiled from source for opencv.

https://flummox-engineering.blogspot.com/2020/02/how-to-install-libjasper-dev-on-ubuntu.html

