The key to success is to store all the information about starts positions and magnetic declination in the most efficient possible way since Arduino does not have much memory to play with.

### Starts

Each star needs a position on the sky at a specific instant T0 in time and then the actual position can be calculated easily by time elapsed from that instant T0.

There are 19 stars which are relevant for astronomical navigation and for each of them we will need Longitude and Latitude at a specific instant. That is 2 X 19 real numbers.

### Sun

If we wanted to include also the sun it would be more complex since the relative position Sun-Earth doesn't repeat exactly every year for the gravitational effect of the other planets. In a way, the Sun appears to be slightly wobbling year after year which requires more information and calculations.

### Magnetic Declination

This is tricky because it doesn't follow any specific pattern and it changes in time and position. Fortunately the changes in a year are minimal, and declination is provided by complex forecasting models by NASA. 

We will use a very rough approximation through interpolation on a grid of points on the planet surface. We will use a very coarse grid, since for each point we will need to store an angle ranging between +/- 60. Yes it's not an error, declination can get very high in proximity of the Poles. Using a 1 minute precision, we will need (60+60)*60 = 7200 steps, corresponding to less than 13 bits. For the sake of simplicity we will use an int for each, which allows a range from -32,768 to 32,767, and we will then calculate the corresponding degrees and minutes, so to avoid calculations with real numbers as far as we can, for the sake of speed.
