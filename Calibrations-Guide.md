# Table of Contents
1. [Making a Setup](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#making-a-setup)
2. [Setting Up GIT Repository with GITLab](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#setting-up-git-repository-with-gitlab)
3. [Submitting Jobs to the Farm](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#submitting-jobs-to-the-farm)
4. [Calibrating](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#calibrating)
5. [Order of Calibrations](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#order-of-calibrations)
6. [Example Calibrations (Before and After Iterations)](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#example-calibrations-before-and-after-iterations)
7. [Troubleshooting](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#troubleshooting)
8. [Tips and Tricks](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#tips-and-tricks)

# Making a Setup
This section outlines how to create the setup file for the new beam time. For deeper and more code-focused instructions, see the page on [How to write a Setup](https://github.com/A2-Collaboration/ant/wiki/How-to-write-a-Setup).

1. Navigate to **ant/src/expconfig/setups**. Copy the last setup file and rename the copy to represent the current setup.
2. Open up the newly created setup file using a text editor. Replace comments of the last setup with the current setup, comment out flags for Broken, BadTDC, and NoCalibFill elements (to be filled it later), and change the time stamp to that of the current beamtime’s start and end dates.
3. In your **ant** directory, create a **build** folder and **cd** into it. Type `cmake ..` and then `make` to compile.
Note: This must be done everytime the setup file is changed.

# Setting Up GIT Repository with GITLab
## Generating an SSH Key
To be able to push and pull from GITLab with your new repository, you'll need to generate an SSH key, as outlined in this section.
1. In your home directory, type `ssh-keygen -t rsa`. When asked to enter a file in which to save the key, simply hit the **enter** key (to save it in your home directory.) At the prompt, enter the password you wish to use. Note: Do NOT forget this password - there is no way of later changing or retrieving it.

2. Use the command `cat .ssh/id_rsa.pub` to print the key to the terminal. Copy this text, which starts with **ssh-rsa**.

3. Sign into GIT Lab using your KPH account and password. Link: [https://pbb-flora.kph.uni-mainz.de:8081/users/sign_in](https://pbb-flora.kph.uni-mainz.de:8081/users/sign_in)

4. Click **Profile settings** in the top right corner. In the menu on the left-hand side, select **SSH Keys**. Then click **Add SSH Key** in the top right.

5. Give your key a title and paste the key you copied from the terminal into the text box labeled **Key**. Click **Add key**.

## Initializing Repository
1. Create a directory outside of your ant directory. It can be called something like **ant_database**.
2. Inside that directory you just created, initialize a GIT repository with the name of your current setup. This can be done with the following code:

`git init <name of setup>` 

For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git_init.png]]

Note: Your GIT repository should have the same name as the setup you’ve
created for your calibrations. 

3. Sign into GIT Lab using your KPH account and password. Link: [https://pbb-flora.kph.uni-mainz.de:8081/users/sign_in](https://pbb-flora.kph.uni-mainz.de:8081/users/sign_in)

4. Click the + sign in the top right-hand side of the page to create a new project. Note: Use the same name that you used to initialize your GIT repository and set it to be public.

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/GITLab_New_Project.png]]

5. Back in the terminal, type the following two lines of commands for a global setup (one at a time):

`git config −−global user.name ”<your first name> <your last name>”`

`git config −−global user.email ”<your KPH email>”`

For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git%20config.png]]

6. In your GIT repository (in the terminal) create a **README** file, add it, and commit it, using the following three lines of commands (to be entered one at a time):

`touch README.md`

`git add README.md`

`git commit -m ”<message>”`

For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/touch_README.png]]
[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git_add_README.png]]
[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git_first_commit.png]]

7. Still in your GIT repository (in the terminal) type the following two commands (one at a time):

`git remote add origin <ssh link given on GITlab page>`

`git push -u origin master`

For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git_remote_add_origin.png]]
[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git_push.png]]

Note: Use the ssh link, not the https link.

# Submitting Jobs to the Farm
1. Make a list of all run files, which usually start with **CBTaggTAPS**. Go through the E-Log (found at https://portal.kph.uni-mainz.de/elog/A2/Main+Logbook+2018/) and note down any files that are not good. This might include junk files, or runs that had errors and were less than ~10 minutes long. If the runs had errors but were ran for a longer period of time they may still having sufficient data to be useful.

2. Create a text file called something like **RunPaths.txt** containing a list of the full paths to the good run files from the beamtime. For example: 

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/Run_Files_List.png]]

3. Create a file called **Antrc**. In this, list all the options you want to pass to Ant. This will be changed for each set of calibrations (see [Order of Calibrations](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#order-of-calibrations) for the order in which calibrations should be done.) For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/Antrc.png]]

Note: `-s Setup_2018_05` doesn't need to be added if the time stamp was properly changed in the setup file; however, it is added here as a precaution to ensure that Ant knows which setup to use.

4. In the same directory as your list of run files and **Antrc** file, submit the jobs to the farm using the following commands:

`AntSubmit −−tag ”<tag>” --clean −−filelist <name of run path file list>.txt`

For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/AntSubmit.png]]

Note: You can run AntSubmit without using the tag command; AntSubmit will just tag your files with ’Ant’ instead of whatever string you would’ve passed it.

# Calibrating
Once the farm has finished the job you've submitted, reference this section for how to run and commit calibrations. Each calibration corresponding to the physics classes you specified in your **Antrc** must be run and then committed before moving to the next. Once all are run and committed once, submit to the farm for the next iteration, if required. After a sufficient amount of iterations, change your **Antrc** file and repeat for the next set of calibrations (see [Example Calibrations (Before and After Iterations)](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#example-calibrations-before-and-after-iterations) for examples of how calibrations should look when they've been iterated enough.) For example, you would calibrate CB Time, commit the new CB_Time calibration file, calibrate and commit PID Time, and so on for all those in the first step in the [Order of Calibrations](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#order-of-calibrations), and then go to the next set of calibrations. In some cases, you would re-submit to the farm for more iterations before the next calibration.

## Running Calibrations
1. Move into your **root** directory from where you submitted the jobs to the farm. This directory is created for you when you submit jobs to the farm, and holds all the root files.
2. Run the following code:

`Ant-calib -s <name of current setup> -c <calibration class> <all output root files from farm> --default`

For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/Ant-calib_CB_Time_*.png]]

3. In the GUI that pops up, you’ll want to make sure all the channel graphs are fitted. If a channel is fitted like the following examples:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/PID_fit.png]]
[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/TAPS_fit.png]]

then hit **Next**(or the **n** key) to move to the next graph. If it is not fitted, see the section [Fitting Histograms](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#fitting-histograms) for how to fit histograms before moving on to the next graph. If there is no data or something unexpected/strange, make a note of it and the channel. Once you go through all of the channels, you can hit **Finish Slice**(or the space bar) to finish the calibration. A bunch of black dots will appear, and if the calibration is well done, they will form a fairly straight line, like so:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/TAPSVeto_black_dots.png]]

Note: The PID Phi Angle calibration will not have a line of black dots, but rather a diagonal line of x's that should look like the following:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/PID_PhiAngle_Calib_3.png]]

## Committing Calibrations
After every calibration, you must commit to the GIT directory you created for the setup and push it. See [Setting Up GIT Repository with GITLab](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#setting-up-git-repository-with-gitlab) for how to set one up.
1. Navigate to your GIT repository in the terminal. It should contain a directory called **calibration**, and likely a **README.md** file.
2. Use the following lines of commands (one at a time) to add the new calibration, commit it, and push it to your GIT repository online:

`git add <name of files you've changed>` or `git add *`

`git commit -m <message about what you've changed/added>`

`git push origin master`

For example:

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git_add_*.png]]
[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git_commit_CB_Time_calibration.png]]
[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/git_push.png]]

Note: Use the command `git status` to check if you have a clean, working tree; if not, you may have missed something you need to commit. Ant-calib will complain if your repository is dirty.

# Order of Calibrations
This section outlines the order in which calibrations should be completed, and the different parameters that may need to be passed. The physics classes listed in each step can be put in the **Antrc** file together, unless otherwise specified. The setup can also be specified in the **Antrc**, although it may not need to be since the setup file should recognize the time the input files were taken.

## 1. Time Offsets and PID Position
When submitting the following jobs to the farm, as outlined in [Submitting Jobs to the Farm](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#submitting-jobs-to-the-farm), be sure to include the command `-S DisableTimecuts=1` in your **Antrc** as well. These should not need very many iterations (likely you'll only need to do them once.)
* CB_Time
* PID_Time
* TAPS_Time
* TAPSVeto_Time
* Tagger_Time
* PID_PhiAngle

Note: During the time calibrations, note down bad channels and later mark them as **BadTDC** in the setup file.

## 2. Pedestals
These are needed for the PID and PbWO4. There are special pedestal runs collected (usually starting with **CBTaggTAPSPed**), so rather than running the calibration over all run files, just run it over these (you may create a separate text file for the run paths for these.) Include `-S DisableThresholds=1` and `-S DisableTimecuts=1` in your **Antrc** file. Pedestals should only require one iteration.
* PID_Energy
* TAPS_Energy

Note: The calibration classes have different names than the physics classes for pedestals; they are **PID_Energy_Pedestals** and **TAPS_Energy_Pedestals**.

## 3. Time Walk
The Time Walk calibration should be performed on the first twenty files (you may create a separate text file for the run paths for these), then one should do an additional **CB_Time** calibration, and finally, one more Time Walk calibration on all data files. Include `-S DisableTimecuts=1` in your **Antrc** file.
* CB_TimeWalk

## 4. Energy Relative Gains
The energy calibrations will require a few iterations (you'll need to re-submit and re-calibrate them multiple times until they look like the examples in [Example Calibrations (Before and After Iterations)](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide#example-calibrations-before-and-after-iterations).) For the CB Energy calibration run over the first twenty files first, then continue iterating over all run files. Note down any Broken TDCs and label them as such in your setup file.
* CB_Energy 

Once CB Energy is done, one can run the rest of the energy calibrations. Note: These must be done after CB Energy because they depend upon CB Energy's calibrations. Again, these will take many iterations.
* TAPS_Energy
* PID_Energy

Note: The calibration classes have different names than the physics classes for energy calibrations; they are **CB_Energy_RelativeGains**, **PID_Energy_RelativeGains**, and **TAPS_Energy_RelativeGains**.

# Example Calibrations (Before and After Iterations)
This section provides examples of what a calibration looks like after one iteration, and what it should look like by the end. If your histograms appear more like the former than the later, it is likely you made a error in calibrating or need to do more iterations. To view your histograms and compare with those below, start ROOT and then type `new TBrowser`.

Note: Some of these histograms were created from single run files, rather than the data of the whole beam time. Your calibrations will likely not require nearly as many iterations (especially for time calibrations.)

## Time Offsets and PID Position
As seen below, you want the data in the time histograms to line up with x=0. The PID graph should line up in diagonals.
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

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/PID_Pedestals_Timing_1.png]]

### TAPS_Energy

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/TAPS_Pedestals_3.png]]

## Energy Relative Gains
### CB_Energy
**Before:**

[[https://github.com/jlchisholm/calibration-wiki-images/blob/master/CB_Energy_1.png]]

(1 iteration)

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
## Submitting the Wrong Jobs
If you find that you've accidentally submitted the wrong job to the farm (i.e. you forgot to change your **Antrc**, or forgot to do a certain type of calibration before another) you can kill the jobs rather than waiting for them to finish by using the following command:

`AntSubmit --tag "<tag used when submitting the jobs>" --killrunning`

## Jobs Getting Stuck in the Farm
If your some jobs seem to be stuck in the farm and not processing (i.e. the time stamp shown with `qstat` isn't changing), use the following command to try them again without having to re-do the entire set of run files:

`AntSubmit --filelist <name of run path file list>.txt --resubmit`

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

## Listing Multiple Files for Calibrations
Rather than listing every output root file, one can use an asterisk (*) to list multiple files at once. An asterisk before text will include every file ending in the text followed by the asterisk, and an asterisk after text will include every file beginning with that text. For example:
* `*.root` will list every file that ends with **.root**
* `calib*` will list every file beginning with **calib**

## Speeding Up Histogram Fitting in the GUI
To speed up the process of fitting histograms in the GUI after running Ant-calib (rather than having to click through every single one), try the following: 
* Check the box near the top that says **AutoContinue**
* Uncheck the box in the upper right corner the says **Show each fit**
* Increase the **Chi2/NDF** limit to something more appropriate for the run (closer to the value output in the terminal)
* Check the box that says **Ignore prev fit params**