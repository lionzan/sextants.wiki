## Let's make it work!
I bought a cheap Chinese version of the Arduino mini pro on Ebay... Let's see if I can make it work!

First thing is to find the right driver for the USB adapter to connect with MAC OSX Mojave. Here a good lead. [Re: In case you are having problems with MacOS Mojave and CH340 USB Drivers](https://forum.arduino.cc/index.php?topic=570440.0) reply #7 has it and eventually takes me to [Downloading and Installing the driver](https://github.com/adrianmihalko/ch340g-ch34g-ch34x-mac-os-x-driver) Now I just followed the instructions and ...

> Yeah the device is there at dev/cu.usbserial-1420 and /dev/cu.wchusbserial1420!

Now it's time to disconnect the usb and wire the Mini Pro to the Usb, connecting VCC, GND, RXD, TXD. And connect again the USB...

> Yes again, Arduino looks alive

Next step, connect the board to [Arduino Create](https://create.arduino.cc). Create sees the 2 options dev/cu.usbserial-1420 and /dev/cu.wchusbserial1420, i Just choose the first one

> Connected!

Well it was a wrong connection and it didn't work. I spent more than an hour searching and i almost got to installing a new bootloader, when instead I did just a very simple mistake in the connections... here's the right scheme:

USB|Pro mini
---|---
GND|GND
VCC|VCC
TXD|RXI
RXD|TXO

I mistakenly connected TX --- TX and RX --- RX :(

> Now working and uploading correctly!

But... it does not auto reset at upload. I lived with it for a while, by pressing reset immediately after launching upload, but it's not the right way. 👎 

the right way is to connect also the 5th pin marked XXX

USB|Pro mini
---|---
GND|GND
VCC|VCC
TXD|RXI
RXD|TXO
XXX|XXX

To the next one...
**[[Connecting Screen]]!**





