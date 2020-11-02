Welcome to the jetson-nano wiki!

Changes to Jetpack 4.4.1:

* Set wifi for all users. Allows the wifi to connect without user login to desktop.
* Disable wlan0 power_save. Change wifi.powersave = 3 to 2.

   `cd /etc/NetworkManager/conf.d/`
  
   `sudo nano default-wifi-powersave-on.conf`
   
