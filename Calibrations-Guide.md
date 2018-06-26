# Table of Contents
1. [Making a Setup](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#making-a-setup)
2. [Submitting Jobs to the Farm](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#submitting-jobs-to-the-farm)
3. [Order of Calibrations](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#order-of-calibrations)
4. [Uploading Calibrations to GITLab](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#uploading-calibrations-to-gitlab)
5. [Example Calibrations (Before and After Iterations)](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#example-calibrations-before-and-after-iterations)
6. [Troubleshooting](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#troubleshooting)
7. [Tips and Tricks](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#tips-and-tricks)

# Making a Setup
This section outlines how to create the setup file for the new beam time. For deeper and more code-focused instructions, see the page on [How to write a Setup](https://github.com/A2-Collaboration/ant/wiki/How-to-write-a-Setup).

1. Navigate to **ant/src/expconfig/setups**. Copy the last setup file and rename the copy to represent the current setup.
2. Open up the newly created setup file using a text editor. Replace comments of the last setup with the current setup, comment out flags for BadTDC (to be filled it later), and change the time stamp to that of the current beamtime’s start and end dates.
3. In your **ant** directory, create a **build** folder and **cd** into it. Type `cmake ..` and then `make` to compile.
Note: This must be done everytime the setup file is changed.

# Submitting Jobs to the Farm
1. Create a text file called something like **RunPaths.txt** containing a list of the full paths to the run files from the beamtime. For example: 

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/Run_Files_List.png]]

Note: You may first want to look through the files and note down files that are not good and shouldn’t be included in this file.

2. Create a file called **Antrc**. In this, list all the options you want to pass to Ant. This will be changed for each set of calibrations (see next section on the page for the order in which calibrations should be done.) For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/Antrc.png]]

3. In the same directory as your list of run files and \textbf{Antrc} file, submit the jobs to the farm using the following commands:

`AntSubmit −−tag ”<tag>” −−clean −−filelist <name of run path file list>.txt`

For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/AntSubmit.png]]

Note: You can run AntSubmit without using the tag command; AntSubmit will just tag your files with ’Ant’ instead of whatever string you would’ve passed it.

# Order of Calibrations
This section outlines the order in which calibrations should be completed (after making a new setup, as in the section above), and the different parameters that may need to be passed. The classes listed in each step can be put in the Antrc file together. 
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
The time walk calibration should be performed on the first twenty files, then one should do an additional CB_Time calibration, and finally, one more time walk calibration on all data files.
* CB_TimeWalk

## Energy Relative Gains

# Uploading Calibrations to GITLab
After running through all the beam files, reference this part of the guide for how to upload your work to GitLab for others to access.

## Setting Up GIT Repository with GITLab
1. Create a directory outside of your ant directory and you can call it something like **ant_database**.
2. Inside that directory you just created, initialize a GIT repository with the name of your current set up (ex. Setup_2018_05). This can be done with the following code:

`git init <name of setup>` 

Note: Your GIT repository should have the same name as the setup you’ve
created for your calibrations. 
3. Sign into GIT Lab using your KPH account and password. Link: [https://pbb-flora.kph.uni-mainz.de:8081/users/sign_in](https://pbb-flora.kph.uni-mainz.de:8081/users/sign_in)

4. Click the + sign in the top righthand side of the page to create a new project. Note: Use the same name that you used to initialize your GIT repository and set it to be public. For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/GITLab_New_Project.png]]

5. Back in the terminal, type the following two lines of commands for a global setup (one at a time):

`git config −−global user.name ”<your first name> <your last name>”`

`git config −−global user.email ”<your KPH email>”`

6. In your GIT repository (in the terminal) create a README file, add it, and commit it, using the following three lines of commands (to be entered one at a time):

`touch README.md`

`git add README.md`

`git commit -m ”<message>”`

7. Still in your GIT repository (in the terminal) type the following two commands (one at a time):

`git remote add origin <ssh link given on GITlab page>`

`git push -u origin master`

# Example Calibrations (Before and After Iterations)
This section provides examples of what a calibration looks like after one iteration, and what it should look like by the end. If your histograms appear more like the former than the later, it is likely you need to do more iterations.

## Time Offsets and PID Position
As seen below, you want the data in the time graphs to line up with x=0. The PID graph should line up in diagonals.
### CB_Time
**Before:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/CB_Time_1.png]]

(1 iteration)

**After:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/CB_Time_3.png]]

(3 iterations)

### PID_Time
**Before:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/PID_Time_1.png]]

(1 iteration)

**After:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/PID_Time_5.png]]

(5 iterations)

### TAPS_Time
**Before:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/TAPS_Time_1.png]]

(1 iteration)

**After:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/TAPS_Time_7.png]]

(7 iterations)

### TAPSVeto_Time
**Before:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/TAPSVeto_Time_1.png]]

(1 iteration)

**After:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/TAPSVeto_Time_5.png]]

(5 iterations)

### Tagger_Time
**Before:**

[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/Example%20Bad%20TDC%20Plot.png]]

**After:**

[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/ProperTDC.png]]

### PID_PhiAngle
**Before:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/PID_PhiAngle_1.png]]

(1 iteration)

**After:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/PID_PhiAngle_3.png]]

(3 iterations)

## Pedestals
### PID_Energy

### TAPS_Energy

## Time Walk
### CB_TimeWalk

## Energy Relative Gains
### CB_Energy
**Before:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/CB_Energy_5.png]]

(5 iterations)

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/CB_Energy_10.png]]

(10 iterations)

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/CB_Energy_15.png]]

(15 iterations)

**After:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/CB_Energy_20.png]]

(20 iterations)

### TAPS_Energy

### PID_Energy

# Troubleshooting
## Fitting Histograms
If your data won't fit itself, try the following:
* Hit **SetDefaults**(or the **d** key) and then **Fit**(or the **f** key). Note: you may have to try this a couple times for it to work.
* Align the blue x0 line with the peak of the data. Then hit **Fit**(or the **f** key).
* Slide the max and min lines to be closer to the peak of the data. Then hit **Fit**(or the **f** key).
* Scale the graph so that you can only see the peak in the data. Then hit **SetDefaults**(or the **d** key) and then **Fit**(or the **f** key).

# Tips and Tricks
## Checking Up on Submitted Jobs
After submitting jobs to the farm, you can see the status of your job and others by typing `qstat` into the terminal. If you’d like to pick out yours specifically rather than everyone’s, you can use the following command:
`qstat | grep <your username>`
## Speeding Up Histogram Fitting in the GUI
To speed up the process of fitting histograms in the GUI after running Ant-calib (rather than having to click through every single one), try the following: 
* Check the box near the top that says **AutoContinue**
* Uncheck the box in the upper right corner the says **Show each fit**
* Increase the Chi2/NDF limit to something more appropriate for the run
* Check the box that says **Ignore prev fit params**