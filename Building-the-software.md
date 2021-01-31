# Build ftcSoundBar's firmware

To flash the ftcSoundBar firmware the first time, you need to install some tools on your PC.

1. git clone -b v4.1 https://github.com/espressif/espidf.git
2. cd esp-idf
3. install.bat on windows systems or install.sh on linux distributions
4. git clone https://github.com/espressif/espadf.git
5. set in esp-idf/export.bat on windows Systems or export.sh on linux systems the variable ADF_PATH. Use the path, where you installed espadf.
6. git clone https://github.com/elektrofuzzis/ftcSoundBar.git
7. run esp-idf/export.bat or esp-idf/export.sh dependend on your OS.
8. cd ftcSoundBar/firmware
9. idf.py build

# Build .so-library - TXT controller only


