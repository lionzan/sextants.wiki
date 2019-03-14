### Tutorials
* [MPU9250 9-axis IMU and Arduino](https://www.lucidar.me/en/inertial-measurement-unit/mpu-9250-and-arduino-9-axis-imu/)
* [Using the MPU9250 to get real-time motion data](https://www.hackster.io/30503/using-the-mpu9250-to-get-real-time-motion-data-08f011)
* [MPU6050 Examples by J Rowberg](https://github.com/jrowberg/i2cdevlib/blob/master/Arduino/MPU6050/examples/MPU6050_DMP6/MPU6050_DMP6.ino)
* [MPU9255](https://forum.arduino.cc/index.php?topic=418665.0)
* [MPU6050](https://playground.arduino.cc/Main/MPU-6050)
* [Realtime planet tracking](https://create.arduino.cc/projecthub/30504/realtime-planet-tracking-system-and-trajectory-prediction-aca8bd)
* It looks this might be the right one [Updated Kris Winer work](https://github.com/hideakitai/MPU9250)
* [Sparkfun arduino lib](https://github.com/sparkfun/SparkFun_MPU-9250_Breakout_Arduino_Library)
* [HowToMechatronics Turtorial](https://howtomechatronics.com/how-it-works/electrical-engineering/mems-accelerometer-gyrocope-magnetometer-arduino/) with different code
* [Full planet tracking project](https://create.arduino.cc/projecthub/30504/realtime-planet-tracking-system-and-trajectory-prediction-aca8bd)
* [MPU with ESP32](http://www.esp32learning.com/code/esp32-and-mpu-9250-sensor-example.php)

MPU9250 could be replaced with [ICM20948](http://www.invensense.com/wp-content/uploads/2018/10/AN-000146-v2.0-TDK_Migration_MPU_9250toICM-20948.pdf) here the [info on 20948 and ESP32](https://www.waveshare.com/wiki/10_DOF_IMU_Sensor_(D))

### Calibration
* [Paper](https://pdfs.semanticscholar.org/bdb0/bf46154008f9f5ff5b67306fc38e358a50a8.pdf?_ga=2.114943552.674910045.1552171016-1834710453.1552171016) 
* [Compass and Accelerometer Calibration](https://thecavepearlproject.org/2015/05/22/calibrating-any-compass-or-accelerometer-for-arduino/)
* [Simple Magnetic Calibration](https://github.com/kriswiner/MPU6050/wiki/Simple-and-Effective-Magnetometer-Calibration)
* [Magnetometer Calibration](https://forum.arduino.cc/index.php?topic=572971.0)
* [Other Magnetometer Calibration](https://www.nxp.com/files-static/sensors/doc/app_note/AN4246.pdf)
* [Accelerometer and Gyroscope Calibration](http://wired.chillibasket.com/2015/01/calibrating-mpu6050/)



According to the excellent work by [Kris Winer](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/blob/master/README.md) the best precision and accuracy achievable is 1° to 2° for heading, and somewhat better for elevation. Considering these are for absolute readings we might be able to do better with relative readings. This is particularly important for the elevation, which for any decent position fix has to be in the order of few minutes of degree, that is 100 times better. One minute in the elevation measure corresponds to 1 mile error in position. One degree is 60 miles!! 

I guess worse case, the instrument will be useful as a starfinder, but with some manipulation we could make it good also for fixing position.

Ideas for getting decent fixing also with poor precision are 
* Take multiple measures and average among them. But this won't eliminate systematic errors unless they cancel out for opposing azimuths. To be tested.
* Take the horizon before the star for each measure, assuming the error remains constant for elevation movement with same azimuth. Apparently this might work since accuracy is normally high even if precision is low. To be tested.



### Calculations
* [Attitude (Declination)](http://www.chrobotics.com/library/attitude-estimation)
### General
* [Affordable 9-DoF Sensor Fusion](https://github.com/kriswiner/MPU6050/wiki/Affordable-9-DoF-Sensor-Fusion)
* [MPU9255 Datasheet](https://stanford.edu/class/ee267/misc/MPU-9255-Datasheet.pdf)

