I bought this [totally undocumented board on ebay...]() As usual, tough to get it started!

![](https://i.ebayimg.com/00/s/MTAxMFgxMDEw/z/w2kAAOSwW75cfZWi/$_12.JPG?set_id=880000500F)

The trick is the 2 jumpers on the left. From p.97 of [BNO-055 Data Sheet](https://www.robot-electronics.co.uk/files/BNO055.pdf) they map as follows:

|Position|Pin ID|Pin number|
|---|---|---|
|Far from chip|PS0|pin 6|
|Close to chip|PS1|pin 5|

Jumper ON sets the pin to 0 ground, jumper OFF the pin is up via a pull up resistor on the board.

Using the info at p.90 of [BNO-055 Data Sheet](https://www.robot-electronics.co.uk/files/BNO055.pdf) the jumpers setup is as follows

|PS1|PS0|Functionality|Close to Chip|Far from Chip|
|---|---|---|---|---|
|0|0|Standard/Fast I2C interface|ON|ON|
|0|1|HID over I2C|ON|OFF|
|1|0|UART Interface|OFF|ON|
|1|1|reserved|OFF|OFF|

The picture above shows a Standard/Fast I2C setup.

