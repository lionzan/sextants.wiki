The key to success is to store all the information about starts positions and magnetic declination in the most efficient possible way since Arduino does not have much memory to play with.

### Stars

Each star needs a position on the sky at a specific instant T0, which we will take J2000 (noon GMT of 1st January 2000) and then the actual position can be calculated easily by time elapsed from that instant J2000.

* [navigation Stars](https://en.wikipedia.org/wiki/List_of_selected_stars_for_navigation)
* [Stellar Day](https://en.wikipedia.org/wiki/Earth%27s_rotation#Stellar_day)
Stellar Day = 86,164.098 903 691 seconds

There are 56 stars which are relevant for astronomical navigation and for each of them we will need sidereal Longitude and Latitude at J2000. We will also store Apparent Magnitude, Identifier and Name.
* **Apparent Magnitude** so to be able to select a subset of stars by Apparent Magnitude
* **Identifier** and **Name** to identify the star in the starfinder.

|Rel.Address|Variable|Type|Size|Notes|
|---|---|---|---|---|
|0x00|SHA|unsigned float|4||
|0x04|Declination|float|4||
|0x08|Apparent Magnitude|float|4||
|0x0C|Identifier|char|6||
|0x12|Name|char|13||
|0x20|TOTAL SIZE|byte|0x1F||

|Variable|Calculation|Notes|
|---|---|---|
|STA_ADDR|STA_BASE + sta * STA_SIZE||
|STA_BASE||Base address of stars table|
|STA_SIZE|32|Size for the full data structure 32 bytes|
|STA_NUM|56|Total number of stars|
|sta||Index of star|
|staTabSize|STA_NUM * STA_SIZE|total size 1792 bytes, next base address + 0x0700|

### Planets

* [Planet Tracking](https://create.arduino.cc/projecthub/30504/realtime-planet-tracking-system-and-trajectory-prediction-aca8bd)
* [Calculation of Planets Ascension and Declination](https://www.hackster.io/30506/calculation-of-right-ascension-and-declination-402218)
* [Source of Calculation above](http://www.stargazing.net/kepler/ellipse.html)
* [Other Calculation](https://www.aa.quae.nl/en/reken/hemelpositie.html)
* [Orbital Elements](https://en.wikipedia.org/wiki/Orbital_elements)
* [NASA Planet Elements 1800ASD-2050AD](https://ssd.jpl.nasa.gov/txt/p_elem_t1.txt)
* [NASA Planets Position formulas](https://ssd.jpl.nasa.gov/txt/aprx_pos_planets.pdf)
* [NASA Ephemerides](https://ssd.jpl.nasa.gov/?ephemerides)


Planet position can be determined by the Planet Orbital Elements, which are given at a specific date e.g. J2000 and then can be used to calculate the position at any date.

Here's an example of a set of Orbital Elements for Mercury on Julian date 2456280.5 (Wednesday, A.D. 2012 Dec 19 at 00:00)

|Planet|Julian Date|Inclination (Deg)|Longitude Ascension Node (deg)|Longitude Perihelion (deg)|Mean Distance (au)|Daily Motion (Deg)|Eccentricity|Mean Longitude (Deg)|
|---|---|---|---|---|---|---|---|---|
|MERCURY|2456280.5|7.0053|48.485|77.658|0.38710|4.09232|0.205636|191.7001|

The data structure and memory map for the Planet Elements is as follows:

|Rel.Address|Variable|Type|Size|Notes|
|---|---|---|---|---|
|0x00|Inclination (deg)|float|4||
|0x04|Longitude Ascension Node (deg)|float|4||
|0x08|Longitude Perihelion (deg)|float|4||
|0x0C|Mean Distance (au)|float|4||
|0x10|Daily Motion (Deg)|float|4||
|0x14|Eccentricity|float|4||
|0x18|Mean Longitude (Deg)|float|4||
|0x1C|Planet Name|char|3|[Mer, Ven, EaM, Mar, Jup, Sat, Ura, Nep, Plu]|
|0X1F|TOTAL SIZE|byte|0x1F||


|Variable|Calculation|Value|Notes|
|---|---|---|---|
|ELE_ADDR|ELE_BASE + pla * ELE_SIZE||we will get the entire array at once, no need to address the individual element)
|ELE_BASE|||Base address of Elements table
|ELE_PLA||9|9 planets|
|ELE_SIZE||0x20|32 bytes|
|TOTAL_SIZE|ELE_SIZE * ELE_PLA|0x20 * 9 = 0x0120|
|ELE_DATE|2451545.0|1st January 2000, 12noon in J2000|
|pla|[0..8]|Mercury, Venus, Earth+Moon, Mars, Jupiter, Saturn, Uranus, Neptune, Pluto|
|eleInd|[0...7]|Inclination (Deg), Longitude Ascension Node (deg), Longitude Perihelion (deg), Mean Distance (au), Daily Motion (Deg), Eccentricity, Mean Longitude (Deg)|

### Sun

For the Sun position we just need to use the Planetary position (above) for the Earth and change sign

### Moon

That's hard, even with elements, the precision is very low unless using hundreds of parameters. Worth thinking but not implemented yet.

[Moon position from elements to 2 arcminutes](http://www.stjarnhimlen.se/comp/ppcomp.html#9)
[Moon to 4 arcminutes](http://www.stargazing.net/kepler/moon2.html)

[Conversion to Azimutal and Topocentric](http://www.stjarnhimlen.se/comp/ppcomp.html#13)
[Apparent size](http://www.stjarnhimlen.se/comp/ppcomp.html#15)
[Rise and Set times](http://www.stjarnhimlen.se/comp/riset.html)



### Magnetic Declination

This is tricky because it doesn't follow any specific pattern and it changes in time and position. Fortunately the changes in a year are minimal, and declination is provided by complex forecasting models by NASA. 

We will use a very rough approximation through interpolation on a grid of points on the planet surface. We will use a coarse grid, since for each point we will need to store an angle ranging between +/- 60. Yes it's not an error, declination can get very high in proximity of the Poles. 
> Not sure if the following is needed, for the moment it's not implemented
_Using a 1 minute precision, we will need (60+60)*60 = 7200 steps, corresponding to less than 13 bits. For the sake of simplicity we will use an int for each, which allows a range from -32,768 to 32,767, and we will then calculate the corresponding degrees and minutes, so to avoid calculations with real numbers as far as we can, for the sake of speed._

The grid will be -180 to +179 (longitude) X -65 to +75 (latitude). We will not extend latitude beyond +75/-65 because we don't expect to be sailing that close to the Poles! 75N is approx Cape Nord and Alaska, whereas 65S is the latitude of Antarctica at Drake Straight. The total number of points would be (180+180)*(75+1+65) = 50,760!!!
 
**edit** we could store data on an 512 kbit EEPROM, corresponding to 64kbyte. Each point will need 1 float for the declination and 1 float for the yearly variation, for a total of 50,760 x 2 float x 4 bytes = 406,080. Still 10x too many! They need to be reduced by a factor of at least 6.3, or 2.52 squared.

With a 2.5 degrees step, the total number is (360/2.5=144) X ((140/2.5=56)+1) = 8,208 which corresponds to 65,664 bytes, just a bit bigger than 65,536 = 64k.

> Even Coarser

Every 5 degrees: 360/5 * (75/5 + 1 + 65/5) = 72 * 29 = 2088

We could use either a 256kbit EEPROM or a 512kbit.

I got my hands on a 256kbit, which allows for 32k of data, that is approx 8,000 floats or 4,000 data points. More than enough with the above coarse grid of 5 x 5 degrees and 2088 data points.

Here's the data structure and memory map.

|Rel.Address|Variable|Type|Size|Notes|
|---|---|---|---|---|
|0x00|Declination (deg)|float|4||
|0x04|Yearly variation (deg/yr)|float|4||
|0x08|TOTAL SIZE|byte|0X08||

|Variable|Calculation|Value|Notes|
|---|---|---|---|
|DEC_ADDR|DEC_BASE + ( ila * DEC_TLO + ilo ) * DEC_SIZE|||
|DEC_BASE|||Base address of Declination table|
|DEC_SIZE||0X08|Datapoint size|
|DEC_LOD|5|LONGITUDE data points delta|
|DEC_LAD|5|LATITUDE data points delta|
|DEC_LAN|75|max N LATITUDE|
|DEC_LAS|65|max S LATITUDE|
|DEC_TLO|360 / DEC_LOD|72|total LONGITUDE data points|
|DEC_TLA|(DEC_LAN + DEC_LAS) / DEC_LAD + 1|29|total LATITUDE data points|
|TOTAL_SIZE|DEC_TLA * DEC_TLO * DEC_SIZE|16,704| 0x4140|
|ilo||index LONGITUDE data point|
|ila||index LATITUDE data point|
|lon|]-180 ... +180] step 5|total 360/5=72|
|lat|[-65 ... +70] step 5|total (75+65)/5+1=29|

Should we use a 512kbit EEPROM we will be able to expand the Declination tables up to the N and S poles and possibly make the deltas smaller. But we will not discuss it now.

It might be useful to keep the Declination data separate from the astronomical data, so we will keep them on 2 separate EEPROMS.

### Base Addresses
|Data Type|Base Address|Unit Size|Records|Total Size|Notes|
|---|---|---|---|---|---|
|Available|0x0000|||0x0800||
|Stars|0x0800|0x20|56|0x0700||
|Available|0x0F00|0x20||0x0900||
|Planets|0x1800|0x20|9|0x0120||
|Sun|0x1920|0x20|1|0x0020||
|Available|0x1940|0x20||0x00C0||
|Declination|0x1A00|0x08|2,088|0x4140||
|Available|0x5B40|||0x24C0||
|Last Address|0x7FFF|

### Writing Data to the EEPROM
We'll write data via serial port with a structure to tell where to store the data.

|Byte|Content|Type|Size|Note|
|---|---|---|---|---|
||Header Block|||
|0x00|Action|integer|2|00=read, 01=write, FF=clear|
|0x02|Base Address|integer|2|
|0x04|Unit Size|integer|2|
|0x06|Number of Records|integer|2|
||Data Block|||
|0x06|...|

### Tools
* [Julian Date Converter](https://aa.usno.navy.mil/data/docs/JulianDate.php)
* [Dec-Hex Converter](https://www.binaryhexconverter.com/hex-to-decimal-converter)
* [Star Data Query](http://simbad.u-strasbg.fr/simbad/sim-fid)

