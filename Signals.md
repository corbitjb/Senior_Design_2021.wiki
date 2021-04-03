### Signals
This page includes a list of the signals used in our project and the backprojection algorithm. All of the codes have a unique -.m file that is called in the base SAR simulator file. 
The parameters sig, t, and long_t are calculated and returned to the simulator file.
The sig vector contains the signal that will pass through the backprojection and matched filtering. 
The t and long_t vectors are used to create a carrier signal (a simple sinusoid) in the simulator file with the same timing as the desired signal.
The parameters acfFlag and plotFlag tell the program whether or not to calculate and display the corresponding plots.
If acfFlag equals 1, the autocorrelation function of the signal is normalized and plotted.
If plotFlag equals 1, the time domain signal is plotted next to the frequency domain of the same signal. 

# Linear Frequency Modulation (LFM, "Chirp") - chirp_v4.m
The first signal that was implemented in the simulator was an LFM signal. LFM, or chirp, signals are commonly used in radar applications. This signal allows the user to input a starting frequency and a final frequency. The frequency is swept linearly from starting frequency to final frequency, and is passed back to the simulator file.

# Barker Code - bpsk_mod.m
A Barker code is a string of binary numbers (either -1 or 1) that has a fixed length that can be 2, 3, 4, 5, 7, 11, or 13. They are desirable signals for radar applications because of their high, narrow main lobes and small sidelobes in their autocorrelation functions. The Barker code is modulated using a binary phase shift-keying (BPSK) method. In this method, a sinusoid is generated. The phase of the sinusoid is dependent on the bit in the string. A value of 1 results of a phase shift of 0 degrees and a value of -1 results in a phase shift of 180 degrees. 