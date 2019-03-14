### Arduino.cc pages
* [Home](https://store.arduino.cc/arduino-pro-mini)
* [Getting Started](https://www.arduino.cc/en/Guide/ArduinoProMini)
### Tutorials
* [Timing](https://www.hackster.io/plouc68000/simplest-uno-digital-clock-ever-4613aa)
* [Using the Arduino Pro Mini 3.3V](https://learn.sparkfun.com/tutorials/using-the-arduino-pro-mini-33v/all)
### Twin arduinos
It appears I will need 2 arduinos since 32k memory in one is not enough. Here's a [tutorial on how to connect them](https://www.instructables.com/id/I2C-between-Arduinos/). The master will be used to manage MCU and screen, the slave to keep time, store data tables, calculate positions of stars and planets, and calculate magnetic declination.

Ehmmm... What about using a more powerful [ESP32 with Buetooth and WiFi](https://www.instructables.com/id/IOT-Made-Simple-Playing-With-the-ESP32-on-Arduino-/)?
