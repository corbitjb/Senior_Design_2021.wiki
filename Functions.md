This page describes all of the Matlab functions written by the group that are used in the SAR simulator.  

### Signals
**chirp_v1.m** - used for generating a chirp signal in the non-GUI version of the SAR simulator  
**chirp_v4.m** - used for generating a chirp signal in the GUI version  
**bpsk_mod.m **- used to generate a Barker code of length n, where n is specified by the user in the GUI  
**costas_code.m** - used to generate a costas coded sinusoid to be used with the GUI version of the SAR simulator  
**golay2.m** - used to generate a Golay signal to be used in the GUI  
*** All of the signals above are described in more detail in the [Signals](https://github.com/corbitjb/Senior_Design_2021/wiki/Signals) page in this wiki ***  

### GUI Utilities
**SignalStudio.mlapp** - This is the app that creates a GUI for use in the SAR simulator. The app was created in Matlab's App Designer, and it is called in SARSimulator_v4.m. The SAR simulator waits for the simulate button to be clicked in the GUI. When the button is clicked, the values are captured and the simulation begins. This app allows the user to compare two signals side-by-side using a constant number of cross-range stops and carrier frequency. The checkboxes in the bottom right are simply used as flags along with an if statement in the simulator file to determine if a piece of code should be executed.  
**getMult.m** - This function takes a label from the drop-down list in the GUI "Hz","kHz","MHz",or "GHz" and converts it to a numerical multiplier.  

### Target Scene Creation
**addMig.m** - This function takes in an x-coordinate, a y-coordinate, and a target scene, and overlays a Mig image on the target scene at the specified location. The function returns the target scene. The Mig image is generated from real radar data from a Mig, supplied by the mig25.mat file. The dimensions of the Mig are 48 by 24 pixels. This is arbitrary and can be changed easily in the function.  
**addTank.m** - This function creates a tank-like shape to overlay on the target scene. It operates exactly like the addMig function, but does not require a .mat file for operation. The dimensions of the tank are 32 by 16 pixels. It should be noted that the tank is a near perfect reflector, while the Mig is not. This results in better resolution from targets that are tanks.  

### Image Quality / Target Recognition
