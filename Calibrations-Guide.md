# Making a Setup

# Order of Calibrations
This section outlines the order in which calibrations should be completed, and the different parameters that may need to be passed. The classes listed in each step can be put in the Antrc file together.
## Time Offsets and PID Position
* CB_Time
* PID_Time
* TAPS_Time
* TAPSVeto_Time
* Tagger_Time
* PID_PhiAngle

Note: During the time calibrations, note down bad channels and later mark them as BadTDC in the setup file.

## Pedestals
These are needed for the PID and PbWO4 and there are special pedestal runs collected. Set DisableThresholds=1 in your Antrc file and DefaultThresholds=0 (this only works if there’s no previous thresholds in the calibration.)
* PID_Energy
* TAPS_Energy

## Time Walk
## Energy Relative Gains

# Submitting Jobs to the Farm
1. Create a text file called something like **RunPaths.txt** containing a list of the full paths to the run files from the beamtime. For example: 
Note: You may first want to look through the files and note down files that are not good and shouldn’t be included in this file.
2. Create a file called **Antrc**. In this, list all the options you want to pass to Ant. For example:
3. To submit the jobs to the farm use the following commands:
`AntSubmit −−tag ”<tag>” −−clean −−filelist <name of run path file list>.txt`
For example:
Note: You can run AntSubmit without using the tag command; AntSubmit will just tag your files with ’Ant’ instead of whatever string you would’ve passed it.

Note: After submitting jobs to the farm, you can see the status of your job and others by typing qstat into the terminal. If you’d like to pick out yours specifically rather than everyone’s, you can use the following command:
qstat | grep <your username>

# Uploading Calibrations to GITLab

## Setting Up GIT Repository with GITLab