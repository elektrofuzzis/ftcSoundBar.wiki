To connect the ftcSoundBar via i²c-bus, you just need a ribbon cable. The software stack is much simpler, so you don't need `libftcSoundBar.so` as well.

* Download `ftcSoundBarI2C.rpp` and `ftcSoundBar_I2C_Example.rpp` from this repo.
* Store `ftcSoundBarI2C.rpp` in ROBOPro's library folder.
* Connect TXT`s extension port with the ftcSoundBar using a 1:1 ribbon cable. You could connect other i²c-devices with the same cable. Their bus addresses need to be different to 0x33, which is the ftcSoundBar's address.
* Checkout the ROBOPro example ftcSoundBar_I2C_Example1.rpp..
* A detailed description of the ROBOPro API is described in ...


**Remarks:**
* MAC-Users: `ftcSoundBarI2C.rpp` is working fine with Parallels and Wine.
* Since the ibraries `ftcSoundBarI2C.rpp` and `ftcSoundBarWifi.rpp` are working on different technologies, programs based on the libraries couldn't switch between the communication protocols.