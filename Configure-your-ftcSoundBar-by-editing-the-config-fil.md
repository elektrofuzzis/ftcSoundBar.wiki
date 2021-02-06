If you like, you could change alle entries in the config file with an editor:

````
WIFI_SSID      - This is your wifi's SSID
WIFI_PASSWORD  - This is your wifi's secret
TXT_AP_MODE    - 0 normal Mode. 1 if you want to use your TXT controller als AP.
I2C_MODE       - 0 no i²C-support. 1 i²c is on, but the soft keys on the board will bei disabled.
STARTUP_VOLUME - Volume setting after reboot. Choose a value between 0 (off) and 100 (max. loudness)
HOSTNAME       - hostname of your ftcSoundBar. If you're just using one ftcSoundBar, don't change this key.
````

Sometimes, it's helpful to work with different config files. Maybe you want to run your ftcSoundBar at home in your local wifi network. Visiting a covention, you might want to use your fischertechnik TXT controller in AP mode. By renaming config fle on the SD-Card you could handle two different versions easily.
