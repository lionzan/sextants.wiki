This is being very hard. Very difficult to find any information. Actually there is too much, but difficult to make sense of it.

I found [this](https://forum.arduino.cc/index.php?topic=334026.0)


* I2C == UNO == PRO
* SCL    SCL    A5
* SDA    SDA    A4

* SPI == UNO == PRO
* clock SCL    SCK    13
* data  SDA    MOSI   11
* CS
* DC=A0  PWM9   09
* RES   GPIO8   08

Then try the following constructor (U8g2 Library) in one of the U8g2 examples:
> U8G2_SSD1306_128X64_NONAME_1_4W_SW_SPI u8g2(13,11,255,9,8)

> (U8G2_R0, /* clock=*/ 13, /* data=*/ 11, /* cs=*/ U8X8_PIN_NONE, /* dc=*/ 9, /* reset=*/ 8 );

If this does not work, then connect dc with GND (instead of pin 9) and try this constructor:
> U8G2_SSD1306_128X64_NONAME_1_SW_I2C u8g2

> (U8G2_R0, /* clock=*/ 13, /* data=*/ 11, /* reset=*/ 8 );

![Image](http://forum.fritzing.org/uploads/default/original/2X/8/8f37e8824c32f88fff5d2672d02e7c183af7b7be.png)
![Image](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/1/0/4/graphicalDatasheet.png)

I followed [this thread](http://forum.arduino.cc/index.php?topic=289282.msg2028189) then [this thread](http://forum.arduino.cc/index.php?topic=252207.0) and I got the logic of connecting pins and declaring them for u8.

Finally from [this one](http://forum.arduino.cc/index.php?topic=448330.0) I got the idea to set the (missing) CS pin to none in the u8 library call... and it worked! Well, almost, there is some odd pixels on on the far right.

So at the moment the connections are as follows:
* GND - GND
* VCC - VCC
* SCL - 13
* SDA - 11 
* RST - 8
* D/C - 9

I noticed that by disconnecting and reconnecting D/C and then resetting PRO MINI the noise on the sides disappears

![Image](https://photos.app.goo.gl/NdTwxScBMXoRrbRi6)