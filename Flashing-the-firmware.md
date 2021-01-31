# Update an existing firmware

If you have 

# Flash the firmware the first time

To flash the firmware the first time, you need a esp flasing tool. If you installed the idf toolchain for building the firmware, you can flush the device very easy. Connect ftcSoundBar's PWR-USB-Port to a power supply and UAT-USB-Port to your PC.

Jump in the firmware directory and run `idf.py -p <COM-Port> flash` to flash the firmware.

Using `idf.py -p <COM-Port> monitor` you could check the ftcSoundBar console.

After flashing, the green LED betwwen esp and dip switches should start flashing. 