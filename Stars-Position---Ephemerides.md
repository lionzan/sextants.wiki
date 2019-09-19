### Tutorials
* [Excellent Tutorial](http://www.stjarnhimlen.se/comp/tutorial.html)
* [Planet Tracking](https://paulplusx.wordpress.com/2016/03/01/rtpts/)
* [Ascension and Declination](https://www.hackster.io/30506/calculation-of-right-ascension-and-declination-402218)


### Data Sources
* [NASA Ephemerides](ftp://ssd.jpl.nasa.gov/pub/eph/planets/ascii/)
* [JPL DE Ephemerides](https://www.projectpluto.com/jpl_eph.htm#getting_de)
* [Code to read, use, and manipulate JPL DE ephemeris data](https://github.com/Bill-Gray/jpl_eph)

The key to success is to store all the information about starts positions and magnetic declination in the most efficient possible way since Arduino does not have much memory to play with.

### Formulas
* [sidereal time at location](https://www.aa.quae.nl/en/reken/sterrentijd.html)
* [star position in azi/ele](https://warwick.ac.uk/fac/sci/physics/research/astro/local_info/mpags/observing.pdf)

### Stars

Each star needs a position on the sky at a specific instant T0, which we will take J2000 (noon GMT of 1st January 2000) and then the actual position can be calculated easily by time elapsed from that instant J2000.

* [navigation Stars](https://en.wikipedia.org/wiki/List_of_selected_stars_for_navigation)
* [Stellar Day](https://en.wikipedia.org/wiki/Earth%27s_rotation#Stellar_day) = 86,164.098 903 691 seconds

There are 56 stars which are relevant for astronomical navigation and for each of them we will need sidereal Longitude and Latitude at J2000. We will also store Apparent Magnitude, Identifier and Name.
* **Apparent Magnitude** so to be able to select a subset of stars by Apparent Magnitude
* **Identifier** and **Name** to identify the star in the starfinder.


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


### Sun

For the Sun position we just need to use the Planetary position (above) for the Earth and change sign

### Moon

That's hard, even with elements, the precision is very low unless using hundreds of parameters. Worth thinking but not implemented yet.

* [Moon position from elements to 2 arcminutes](http://www.stjarnhimlen.se/comp/ppcomp.html#9)
* [Moon to 4 arcminutes](http://www.stargazing.net/kepler/moon2.html)
* [Moon](http://njsas.org/projects/tidal_forces/altaz/pausch/ppcomp.html)
* [super precise](https://www.nrel.gov/docs/fy10osti/47681.pdf)

Orbital elements of the Moon:
*    N = 125.1228 - 0.0529538083 * d
*    i = 5.1454
*    w = 318.0634 + 0.1643573223 * d
*    a = 60.2666  (Earth radii)
*    e = 0.054900
*    M = 115.3654 + 13.0649929509 * d

First compute:
*    Ms, Mm             Mean Anomaly of the Sun and the Moon
*    Nm                 Longitude of the Moon's node
*    ws, wm             Argument of perihelion for the Sun and the Moon
*    Ls = Ms + ws       Mean Longitude of the Sun  (Ns=0)
*    Lm = Mm + wm + Nm  Mean longitude of the Moon
*    D = Lm - Ls        Mean elongation of the Moon
*    F = Lm - Nm        Argument of latitude for the Moon

Add these terms to the Moon's longitude (degrees):
*    -1.274 * sin(Mm - 2*D)          (the Evection)
*    +0.658 * sin(2*D)               (the Variation)
*    -0.186 * sin(Ms)                (the Yearly Equation)
*    -0.059 * sin(2*Mm - 2*D)
*    -0.057 * sin(Mm - 2*D + Ms)
*    +0.053 * sin(Mm + 2*D)
*    +0.046 * sin(2*D - Ms)
*    +0.041 * sin(Mm - Ms)
*    -0.035 * sin(D)                 (the Parallactic Equation)
*    -0.031 * sin(Mm + Ms)
*    -0.015 * sin(2*F - 2*D)
*    +0.011 * sin(Mm - 4*D)

Add these terms to the Moon's latitude (degrees):
*    -0.173 * sin(F - 2*D)
*    -0.055 * sin(Mm - F - 2*D)
*    -0.046 * sin(Mm + F - 2*D)
*    +0.033 * sin(F + 2*D)
*    +0.017 * sin(2*Mm + F)

Add these terms to the Moon's distance (Earth radii):
*    -0.58 * cos(Mm - 2*D)
*    -0.46 * cos(2*D)

--

* [Conversion to Azimutal and Topocentric](http://www.stjarnhimlen.se/comp/ppcomp.html#13)
* [Apparent size](http://www.stjarnhimlen.se/comp/ppcomp.html#15)
* [Rise and Set times](http://www.stjarnhimlen.se/comp/riset.html)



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