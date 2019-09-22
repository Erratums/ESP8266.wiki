[![](https://github.com/Erratums/ESP8266/blob/master/images/esp8266-relay-module.png)](https://erratums.com/ocart2/index.php?route=product/product&product_id=70)   

### Buy online now
- [Buy from our store](https://erratums.com/ocart2/index.php?route=product/product&product_id=90)
- [Buy from Amazon](https://www.amazon.in/dp/B07VH6WTRK?m=A3HAGIAPX2OISQ)

## About Relay Module
* This is an esp8266 based relay module. 
* Wide voltage input, input voltage: DC 7V - DC 25V
* Input overvoltage protection, input with TVS, voltage exceeding 33V, automatic protection
* Input overcurrent protection
* 220V 10A relay, one normally open, one normally closed
* It's using Optocoupler 
* 5v working voltage    

## How to use pre-programmed module
* Power the device with 12v [DC] power supply 
* Once it's ON, you will notice a new WiFi network `ES-1CH-Relay`, connect to that network using password `trytest123`
* Once connected, use your browser [Google Chrome] and go to 192.168.4.1 [there is a chance the IPAddress is different]
* From this page 
  * You can control the device with `Turn On` and `Turn Off` buttons 
  * You can configure **your WiFi router Name and Password here**
  * You can set the **Topic Name** here. This should be a unique `Name` which should be used to control device remotely from our server [here](https://erratums.com/projects/sample/mqttClient/MQTTTest.html)
  * To use topic name use above link with parameter topic. Sample is [here](https://erratums.com/projects/sample/mqttClient/MQTTTest.html?topic=testtopic)
* **Please Note:** It is not possible to change the Hotspot name or password without [Reprogramming Device](https://github.com/Erratums/ESP8266/wiki/ESP8266-1-channel-relay-module#how-to-program-) with [Sample MQTT code](https://github.com/Erratums/ESP8266/wiki/ESP8266-1-channel-relay-module#sample-code-mqtt)     

## How to add DIY relay modules to Smart Access
[![How to add DIY relay modules to Smart Access](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/youtube-image.png)](https://youtu.be/rWmc-fuXay8)

## How to program ?

> If you don't know how to install ESP8266 into Arduino IDE, please refer this link   
> [**How to install ESP8266 in Arduino**](How-to-Install-esp8266-on-Arduino)

>If you don't know how to program ESP01S, please refer this link   
> [**How to program ESP01S**](How-to-program-ESP01S)       

---
**Note: Closing the Jumper will boot the Module in Programming Mode**
```diff
- To program module [ESP8266], we need to close the jumper [P3] 
- as shown in the below Image

+ For normal use, just open or unplug the jumper
```
---

### Upload code to the module    
* USB to TTL converter. You can buy it [here](https://erratums.com/ocart2/index.php?route=product/product&product_id=65).
* External Power Supply [Tested with 12v]
* **To program the board, we need to close the jumper P3. You can see in the below image**
* Connect the power supply to board
* Connect Rx/Tx to Tx/Rx of TTL converter
* Connect ground of board to ground of TTL converter
* No need to connect Vcc to TTL converter. We are already using external power supply
* Connect TTL converter to computer and upload the code 
> **Select board type ESP8266 Generic**       

|[![](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp8266-relay-program-1.JPG)](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp8266-relay-program-1.JPG)|[![](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp8266-relay-program-2.JPG)](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp8266-relay-program-2.JPG)|
|-|-|

### Sample Code [Basic]
You can get sample code from our [Github repository](https://github.com/Erratums/ESP8266/tree/master/ESP8266-Relay-Module-1CH/Basic)   
* This is a simple code using which you can control the relay via device WiFi Hotspot
* Once the code is uploaded, turn off the module and **remove the boot jumper** power on relay module 
* You will notice a new WiFi network `ES-1CH-Relay`, connect to that network using password `trytest123`
* Then use your browser [Google Chrome] and go to `192.168.4.1` [there is a chance the IPAddress is different]
* You will see the page as below. You can control the relay through this page    

* [![](https://github.com/Erratums/ESP8266/blob/master/images/esp01-relay-1-software.jpeg)](https://github.com/Erratums/ESP8266/blob/master/images/esp01-relay-1-software.jpeg)

### Sample Code [MQTT]
> If you don't know how to install MQTT library on Arduino, please refer this link   
> [**How to Install MQTT library on Arduino**](How-to-Install-MQTT-library-on-Arduino)    

> **If you are interested to setup your own MQTT Broker**, please refer this link   
> [**How to setup free MQTT Broker**](https://github.com/Erratums/ESP8266/wiki/How-to-setup-free-MQTT-Broker)

You can get sample code from our [Github repository](https://github.com/Erratums/ESP8266/tree/master/ESP8266-Relay-Module-1CH/MQTT)   
* Using this code you can control relay module from any where through internet 
* This can only be used for non commercial propose. We are using free MQTT server from [Beebotte](https://beebotte.com)
* Once the code is uploaded, you can use our test client page [MQTT Smart Switch](https://erratums.com/projects/sample/mqttClient/MQTTTest.html) to switch relay 
* If you have changed the `Topic Name` in the code, then use that name here 

* [![](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp01-relay-1-software-mqtt.jpeg)](https://erratums.com/projects/sample/mqttClient/MQTTTest.html)
* You can also control the relay and change settings by connecting to Hotspot [192.168.4.1]
* [![](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp01-relay-1-software-mqtt-server.png)](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp01-relay-1-software-mqtt-server.png)