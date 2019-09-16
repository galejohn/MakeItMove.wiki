NodeMCU blablabla

You'll need a computer with the Arduino IDE and the CP210x Virtual Com Port Driver (VCP) installed.

[Arduino IDE](https://www.arduino.cc/en/Main/Software)
[CP210x VCP Driver](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)

In the Arduino IDE, go to File > Preferences, and add:
"https://github.com/esp8266/Arduino/releases/download/2.5.2/package_esp8266com_index.json"
to Additional Boards Manager URLs.

*** 
Note: In NodeMCU/ESP8266 projects that you find on the internet, the URL is:
"http://arduino.esp8266.com/stable/package_esp8266com_index.json", which is always the most current stable version,
BUT we can't use that one because the district web blocking software ContentKeeper blocks it.
***
 


 
