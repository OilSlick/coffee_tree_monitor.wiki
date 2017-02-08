To have a sensor connected to the Internet is one of the larger hurdles of this project. I am currently exploring an Arduino-compatible board from Adafruit that has a built-in cell phone module that will allow me to connect to the Internet over the aging 2G network. This 2G limitation is significant, as I can't find any 2G SIM cards in Singapore (Singapore is turning off all 2G service on April 1st). 

## Current Prototype ##

In order to get started with *something* I chose Adafruit's Feather series boards. I'd like to stick to a 3V system to minimize power usage, given that the sensors will be deployed in the field and running on solar power.

I hope to ultimately use a [Feather Fona](https://learn.adafruit.com/adafruit-feather-32u4-fona?view=all) so that each sensor can upload data to the Internet independently. Unfortunately, Adafruit's 3G version isn't ready for mainstream use and 2G is quickly being phased out of cellular networks. Here in Singapore, 2G cards are no longer available and the network itself will be turned off on April 1st. So my best option right now to test most things is the [Adafruit Feather Huzza](https://learn.adafruit.com/adafruit-feather-huzzah-esp8266?view=all), which utilizes an ESP8266 chip as the main processor and for WiFi access. It's a great platform to use but one problem is the difference in the size of available flash. With the Huzzah, I have 4MB of space available for code and libraries and with the Fona I only have 32KB. Quite a difference!

However, using the Huzzah allows me to attach some sensors and connect the unit to the Internet to test with online data logging. I currently have the prototype connected and uploading three data sets to [Adafruit's IO page](https://io.adafruit.com/mcwresearch/feeds/test-coffee-tree-monitor.lux), which graphs the data (you'll need to create a free Adafruit IO account to view the data).

![Lux Graph at Adafruit IO ](https://github.com/OilSlick/coffee_tree_monitor/blob/master/images/IO_-_Feed__Lux.png)

The prototype also logs all data to a local, micro SD card. Currently the sensor reads and records data every sixty seconds, both locally and to the Internet. But to save power, I imagine I'll eventually change the Internet logging to every hour during daylight and less frequently at night (when the sensor is running solely on limited battery power). 

## Parts List ##

These are the current parts I have installed:

* [Feather Huzzah](https://learn.adafruit.com/adafruit-feather-huzzah-esp8266?view=all)
* [Feather Adalogger FeatherWing](https://learn.adafruit.com/adafruit-adalogger-featherwing?view=all)
* [FeatherWing Proto](https://www.adafruit.com/products/2884)
* [TSL2561 Lux Sensor](https://learn.adafruit.com/tsl2561?view=all)
* [BMP180 Pressure/Temperature Sensor](https://www.adafruit.com/product/1603)
* [NCR18650B Li-ion battery](https://www.amazon.com/Panasonic-NCR18650B-3400mAh-Rechargeable-Battery-Green/dp/B00DHXY72O)
* All contained in a rugged [Pelican 1010 case](https://www.amazon.com/Pelican-1010-Micro-Black-Clear/dp/B001CCZF6E) 