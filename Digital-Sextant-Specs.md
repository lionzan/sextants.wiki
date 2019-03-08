# Specifications
* [Main Functions](#main-functions)
* [Components](#components)

## Main Functions

> * [Starfinder](#starfinder)
> * [Artificial Horizon](#artificial-horizon)
> * [Position Fix](#position-fix)


### Starfinder

The **Starfinder** is an interactive map to the stars. It can be used in 2 ways: [Select and Find](select-and-find) to look for a specific star, or [Point and Read](#point-and-read) to point to a star and know which star it is. 

It includes 56 stars and it can be expanded to many more depending on the type of EEPROM used (`yet to be implemented`).

For each star the parameters shown includes
* Name of the Star
* Identification code of the star  
* Apparent Magnitude
* Elevation and Azimuth from the current position

More information details can be included (`yet to be implemented`)

#### Select and Find

In the **Select and Find** mode, a star is selected from a list on the screen and the Starfinder

* shows on the screen a list of info about the star
* and – if visible – guides the user to point the instrument to the star

The list to select from can be sorted and filtered in various ways with the star parameters

**Select and Find Adjustable Parameters**
* `Min Apparent Magnitude`
* `Max Apparent Magnitude`
* `Min Elevation`
* `Max Elevation`
* `Min Azimuth`
* `Max Azimuth`
* `Parameter Presets` e.g. *Planets*, *alfa-Constellations*, *Twilight Stars* 

#### Point and Read

In the **Point and Read** mode the instrument is pointed to the sky and it guides the user to the closest star. When confirmed by the user, the display shows the information about the star.

At any position of the instrument, the closest star is identified and the user is guided towards the star through acoustic and visual cues.

**Acoustic Cues**
* a series of beeps indicates the distance from the star, the closer the faster repetition (like in assisted car parking)

**Visual Cues**
* an arrow on the in-scope screen shows in which direction to move the scope
* the name of the star appears on the in-scope screen when the star becomes visible in the scope (or is within a specific radius from its centre)

When the star is visible in the scope (or within a specific radius from its centre) it can be `locked` by pressing the shooter button and both the in-scope and external displays will show the star's detailed information.

**Point and Read Adjustable Parameters**
* `Minimum Apparent Magnitude`
* `Maximum Apparent Magnitude`
* `Radius from Centre of scope` for star `locking`

### Artificial Horizon
The **Artificial Horizon** function shows a line representing the horizon on the in-scope display. It can be used 

* to calibrate the instrument when knowing the exact height over sea level, or
* to determine the instrument's height over sea level.

### Bearing Compass

> uses declination correction
> does it use magnetic-geographic correction?

### Sextant for Position Fix

The instrument can be used as a traditional sextant to fix the observer's position. 

#### Single Star

In [Single Star](#single-star) mode an approximate position fix is obtained by determining a star's Elevation (like in a traditional sextant) and Azimuth (like from a traditional compass) at the same instant, thus defining a circle of possible points via elevation and the specific point on that circle via azimuth.

The operations

#### Multiple Stars

## Components