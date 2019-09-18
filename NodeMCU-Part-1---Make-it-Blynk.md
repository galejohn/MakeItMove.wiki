The NodeMCU is a super-cheap (~$7) board that can control lights, motors, servos, and other stuff, and you can talk to it from your phone with WiFi! There are several ways to program NodeMCU boards - for this project, we'll use the Arduino IDE.

You'll need a computer with the Arduino IDE and the CP210x Virtual Com Port Driver (VCP) installed. Someone with Admin privileges will do this:

> [Arduino IDE](https://www.arduino.cc/en/Main/Software)

> [CP210x VCP Driver](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)

> In the Arduino IDE, go to File > Preferences, and add:
> "https://github.com/esp8266/Arduino/releases/download/2.5.2/package_esp8266com_index.json"
> to Additional Boards Manager URLs.

> _*** _
> _Note: In NodeMCU/ESP8266 projects that you find on the internet, the URL is:_
> _"http://arduino.esp8266.com/stable/package_esp8266com_index.json", which is always the most current stable version,_
> _BUT we can't use that one because the district web blocking software ContentKeeper blocks it._
> _***_

> In Tools > Board, select NodeMCU 1.0 (ESP-12E Module).

> In Tools select:
> * Upload Speed: "921600"
> * Flash Size : "4M (3M SPIFFS)"
> * Debug Port : "Disabled"
> * Debug Level: "None"
> * IWIP Variant: "V2 Lower Memory"
> * CPU Frequency: "80Mhz"
> * Erase Flash: "Only Sketch"


***
Connect the NodeMCU board to the computer USB port. Windows will pick a port number. 
In Tools > Port, select a likely port number. There may be a couple of port numbers to choose from - when you choose the right one, the Arduino IDE will show a message like this: "NodeMCU 1.0 (ESP-12E Module) on COM4" in the lower right corner. (Your COM port number may be different.)

Now you can make an LED blink, to test that everything is working OK so far. 
Upload an Example sketch:

In Files > Examples > ESP8266, select the Blink Example, and upload it.
The onboard blue LED should start to blink. 
###Great! The NodeMCU is working, and you can make an onboard LED blink from code in the Arduino IDE.###


###Next, control the NodeMCU from a mobile phone###
We're going to use an Internet of Things (IoT) platform to connect them together.

For this project, we'll use the Blynk platform, because it's free, easy, and it has apps for Android and iOS phones.




 


 
