The fischertechnik TX controller doesn't have a wifi card. So you need to work with a ribbon cable. Since TX is a 5V controller, you need a level shifter like [ftExtender](https://gundermann-software.de/produkt/ft-extender/).

* Download `ftcSoundBarI2C.rpp` and `ftcSoundBar_I2C_Example.rpp` from this repo.
* Store `ftcSoundBarI2C.rpp` in ROBOPro's library folder.
* Connect TX`s extension port with the ftExtender using a 1:1 ribbon cable. Use another 1:1 ribbon cable to connect ftExtender and ftcSoundBar. You could connect other i²c-devices with the same cable. Their bus addresses need to be different to 0x33, which is the ftcSoundBar's address.
* Checkout the ROBOPro example ftcSoundBar_I2C_Example1.rpp..
* A detailed description of the ROBOPro API is described in ...


**Remarks:**
* MAC-Users: `ftcSoundBarI2C.rpp` is working fine with Parallels and Wine.