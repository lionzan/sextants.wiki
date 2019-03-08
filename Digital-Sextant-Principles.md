### Master
The master uses several I2C inputs 
* Yaw Pitch Roll from YPR I2C slave - all calculations performed by a MiniPro connected as slave module
* Clock via I2C - normal I2C slave module
* OLED via I2C - normal I2C slave display OR I2C slave with MiniPro
* Ephemerides data stored on an EEPROM via I2C

**Master Activities**
* I2C data exchange via Wire
* 3 buttons with anti-bounce (possibly with separate I2C MiniPro unit for buttons?)
* multiple operating functions logic
* clock data interpretation
* EEPROM data access and update
* control display in multiple modes
* YPR stabilisation - done on I2C slave module with MiniPro

### YPR I2C Slave
The YPR slave incorporates a MiniPro and MPU9250, to perform all the calculations to stabilise the reading from the MPU to be useable. The calculations are based upon Mahony Madgwick algorthms. The YPR returns Yaw Pitch Roll via I2C on demand.



 