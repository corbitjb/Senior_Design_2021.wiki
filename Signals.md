
This page includes a list of the signals used in our project and the backprojection algorithm. All of the codes have a unique -.m file that is called in the base SAR simulator file.  
The parameters sig, t, and long_t are calculated and returned to the simulator file.  
The sig vector contains the signal that will pass through the backprojection and matched filtering.  
The t and long_t vectors are used to create a carrier signal (a simple sinusoid) in the simulator file with the same timing as the desired signal.  
The parameters acfFlag and plotFlag tell the program whether or not to calculate and display the corresponding plots.  
If acfFlag equals 1, the autocorrelation function of the signal is normalized and plotted.  
If plotFlag equals 1, the time domain signal is plotted next to the frequency domain of the same signal.  
Note that Matlab operates in radians, not degrees. Degrees are taken in as user input and converted to radians.  

### Linear Frequency Modulation (LFM, "Chirp") - chirp_v4.m
The first signal that was implemented in the simulator was an LFM signal. LFM, or chirp, signals are commonly used in radar applications. This signal allows the user to input a starting frequency and a final frequency. The frequency is swept linearly from starting frequency to final frequency, and is passed back to the simulator file.

### Barker Code - bpsk_mod.m
A Barker code is a string of binary numbers (either -1 or 1) that has a fixed length that can be 2, 3, 4, 5, 7, 11, or 13. They are desirable signals for radar applications because of their high, narrow main lobes and small sidelobes in their autocorrelation functions. The Barker code is modulated using a binary phase shift-keying (BPSK) method. In this method, a sinusoid is generated. The phase of the sinusoid is dependent on the bit in the string. A value of 1 results of a phase shift of 0 degrees and a value of -1 results in a phase shift of 180 degrees. 

### Costas Code - costas_code.m
A Costas code is a signal commonly used in doppler radar for weather predictions. This code is similar to the chirp signal in the sense that they are both comprised of multiple frequencies. It is different, however, because the frequencies jump from one frequency to the next, in a pre-determined, nonlinear order. The two lengths of Costas codes built into the simulator are 8 and 10. The user can then choose a starting frequency and a final frequency, and a signal is created. 

### Golay Code - golay2.m
A Golay code is a binary signal that is used when error-correcting is needed. One example of an implementation of a Golay code is on the Voyager spacecrafts in the late 1970s and early 1980s. The codes were used to transmit photos of Jupiter and Saturn. Golay signals allowed for higher quality images because of their error correcting capabilities. The Golay code was implemented in the SAR simulator using a built-in Matlab function called "wlanGolaySequence(length)" where length can be 32, 64, or 128. Note that this is part of the wlan toolbox. This code generates vectors Ga and Gb. These vectors are both modulated using Quadrature Phase Shift Keying (QPSK) and the two signals are added together. This is done because utilizing both vectors is paramount to the Golay signal. Note that xcorr(Ga) + xcorr(Gb) results in a perfect delta function. 