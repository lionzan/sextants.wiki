The screen is a 128X64 OLED display. It is used to show information and reference lines to the user while looking through the telescope wiewfinder. This is done through a 45-degrees-angled glass in front of the telescope plus a lens in front of the display to focus correctly (yet to be tested). 

OLED was chosen because black areas are completely dark, with no backlight as in an LCD. Absence of light is important to use in the night.

128X64 is the maximum size currently available. With this 2:1 ratio, the display should ideally be mounted in portrait orientation to show information on the far top and bottom of the viewfinder. This in turn requires the ability to rotate the content and mirror it.

I found various libraries for the I2C OLED combined with the ESP32

* [Adafruit](https://lastminuteengineers.com/oled-display-esp32-tutorial/)
* [U8G2](https://github.com/pcbreflux/espressif/tree/master/esp32/app/ESP32_int_hall_sensor/main/u8g2)
* [ThingPulse](https://github.com/ThingPulse/esp8266-oled-ssd1306)

For the moment the one which gave me the required flexibility and relative ease of coding is the ThingPulse, although it doesn't allow rotation (for now).
