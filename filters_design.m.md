# **filters_design.m**

***

It's a script created to design a set of digital prototype filters. All of them have cuttof frequency 1/4 (1 means Nyquist frequency), passband ripple 0.01 and stop attenuation -40dB.

The differences between each filter are the transition bandwidth and the type of filter. The order of each filter depends on the transition bandwidth and type of filter.

The following filter prototypes have been included in the first version of the script:
* Butterworth 1/8 transition band
* Butterworth 1/16 transition band
* Elliptic 1/8 transition band
* Elliptic 1/16 transition band
* Elliptic 1/32 transition band
* Elliptic 1/64 transition band
* Remez fir 1/8 transition band
* Remez fir 1/16 transition band
* Remez fir 1/32 transition band
* Remez fir 1/64 transition band

The script gives a menu to allow the user to select the type of filter to design and plot the following figures:

* Spectral behaviour
* Response to the step signal (useful to see the delay and overshoot)
* Input signal composed by a senoidal at 0.25 (the banspass edge) and at 0.5 (in the stopband) and the filtered signal (removed the 0.5 senoidal)
* The spectrum of the filtered signal

The script allows the user to generate a cpp file with the filter coefficients, to be included in a external Cpp project.

This script uses the function **store_filter.m** to create the coefficients file.