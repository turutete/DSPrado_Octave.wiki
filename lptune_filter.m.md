# Prototype

[B,A]=lptune_filter(Fp,Fs)

# Description

This function returns the coefficients [B,A] of a LP IIR filter with cutoff frequency Fp [Hz] when using a sampling frequency Fs [Hz].

The filter is designed through spectral transformation. Therefore, it is used an IIR LP ellitic filter of N=5 order, with cuttof frequency 0.25, passband ripple 0.01 and -40dB attenuation in the stop band.

Spectral transformation is done by using the Constantinides's LP to LP transformation equations.