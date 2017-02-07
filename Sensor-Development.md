
The goal of the project is to observe the differences between shaded and unshaded coffee trees. Having never done anything like this before, I fully expect to find things I should be monitoring and aren't and things I am monitoring that I don't need. 

My overarching goals for the sensor itself are:

* Be powered nearly indefinitely via solar power and strong batteries
* Log locally as well as in real time to the Internet
* Log data consistently between sensors (i.e. to have comparable data between shaded/unshaded trees)
* Log data with a high enough resolution to be useful
* Be modular so that it is easy to expand the sensor network for this and future projects

To have a sensor connected to the Internet is one of the larger hurdles of this project. I am currently exploring an Arduino-compatible board from Adafruit that has a built-in cell phone module that will allow me to connect to the Internet over the aging 2G network. This 2G limitation is significant, as I can't find any 2G SIM cards in Singapore (Singapore is turning off all 2G service on April 1st). Therefore I am currently working with [a board based on the ESP8266 chip](https://learn.adafruit.com/adafruit-feather-huzzah-esp8266?view=all) that allows me to connect the sensor to my home WiFi for testing.

