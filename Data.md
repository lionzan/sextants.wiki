The key to success is to store all the information about starts positions and magnetic declination in the most efficient possible way since Arduino does not have much memory to play with.

### Stars

Each star needs a position on the sky at a specific instant T0 in time and then the actual position can be calculated easily by time elapsed from that instant T0.

There are 19 stars which are relevant for astronomical navigation and for each of them we will need sidereal Longitude and Latitude at a specific instant. That is 2 X 19 floats or 152 bytes total.

### Sun

If we wanted to include also the sun it would be more complex since the relative position Sun-Earth doesn't repeat exactly every year for the gravitational effect of the other planets. In a way, the Sun appears to be slightly wobbling year after year which requires more information and calculations.

### Planets

There might be the chance to include also planets in our scope, see 

* [Planet Tracking](https://create.arduino.cc/projecthub/30504/realtime-planet-tracking-system-and-trajectory-prediction-aca8bd)
* [Calculation of Planets Ascension and Declination](https://www.hackster.io/30506/calculation-of-right-ascension-and-declination-402218)
* [Orbital Elements](https://en.wikipedia.org/wiki/Orbital_elements)
* [Planet Elements calculations](http://www.iausofa.org/2016_0503_C/sofa/plan94.c)

The Heliocentric Planet Orbital Elements Referred to the Mean Equinox and Ecliptic of Date are (Example for Mercury on Jan -12 2013)

|Planet|Julian Date|Inclination (Deg)|Longitude Ascension Node (deg)|Longitude Perihelion (deg)|Mean Distance (au)|Daily Motion (Deg)|Eccentricity|Mean Longitude (Deg)|
|---|---|---|---|---|---|---|---|---|
|MERCURY|2456280.5|7.0053|48.485|77.658|0.38710|4.09232|0.205636|191.7001|

we just need one set of elements per planet at a fixed date, then we will be able to calculate position at current date.

With this conditions there are actually just 7 floats per planet and date. The Memory Table for the Planet Elements is as follows:

|Variable|Calculation|Notes|
|---|---|---|
|ELE_ADDR|ELE_BASE + pla * ELE_SIZE + eleInd * 4
|ELE_BASE||Base address of Elements table
|eleTabSize|ELE_SIZE * 9| 9 planets
|ELE_SIZE|7*4|7 elements * 4 bytes|
|ELE_DATE| 2451545.0|1st January 2000, 12noon in J2000|
|pla|[0..8]|Mercury, Venus, Earth+Moon, Mars, Jupiter, Saturn, Uranus, Neptune, Pluto|
|eleInd|[0...7]|Inclination (Deg), Longitude Ascension Node (deg), Longitude Perihelion (deg), Mean Distance (au), Daily Motion (Deg), Eccentricity, Mean Longitude (Deg)|


### Magnetic Declination

This is tricky because it doesn't follow any specific pattern and it changes in time and position. Fortunately the changes in a year are minimal, and declination is provided by complex forecasting models by NASA. 

We will use a very rough approximation through interpolation on a grid of points on the planet surface. We will use a very coarse grid, since for each point we will need to store an angle ranging between +/- 60. Yes it's not an error, declination can get very high in proximity of the Poles. Using a 1 minute precision, we will need (60+60)*60 = 7200 steps, corresponding to less than 13 bits. For the sake of simplicity we will use an int for each, which allows a range from -32,768 to 32,767, and we will then calculate the corresponding degrees and minutes, so to avoid calculations with real numbers as far as we can, for the sake of speed.

The grid will be -180 to +179 (longitude) X -65 to +75 (latitude). We will not extend latitude beyond +/- 60 because we don't expect to be sailing that close to the Poles! 75N is higher North than Cape Nord and Alaska, whereas 65S is the latitude of Antarctica at Drake Straight. The total number of points will be (180+180)*(75+1+65) = 50,760!!! That's impossible, not enough room on Arduino.
 
**edit** we can store data on an 512 kbit EEPROM, corresponding to 64kbyte. Each point will need 1 float for the declination and 1 float for the yearly variation, for a total of 50,760 x 2 float x 4 bytes = 406,080. Still 10x too many! They need to be reduced by a factor of at least 6.3, or 2.52 squared.

With a 2.5 degrees step, the total number is (360/2.5=144) X ((140/2.5=56)+1) = 8,208 which corresponds to 65,664 bytes, just a bit bigger than 65,536 = 64k.

> Coarser!

Every 5 degrees: 360/5 * (75/5 + 1 + 65/5) = 72 * 29 = 2088 ... possibly still too many!

Every 10 degrees: 36 * (14+1) = 540 ... that might be right!

if every 10 degrees, with that subdivision we would use points on 10*n+5 latitude, with n in [-7, +7], thus skipping the equator, but not a big deal, there's nothing special there from the declination perspective!

So we're going to use 540 integers and then interpolate. We will avoid any adjustment for time, and we will instead upload a new declination table every year.

|15X36|Long|1|2|...|19||35|36|
|---|---|---|---|---|---|---|---|---|
|**Lat**||-180|-170|...|0|...|160|170|
|**1**|-65|
|**2**|-55|
|**3**|-45|
|**4**|-35|
|**5**|-25|
|**6**|-15|
|**7**|-5|
|**8**|5|
|**9**|15|
|**10**|25|
|**11**|35|
|**12**|45|
|**13**|55|
|**14**|65|
|**15**|75|

> UPDATE - since we're now going to use an EEPROM to store data, the limitation above is looser.
We could use either a 256kbit EEPROM or a 512kbit.

I got my hands on a 256kbit, which allows for 64k of data, that is 16,000 floats



