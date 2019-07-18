# Introduction

Before commencing a Tagging Efficiency, ensure that the Tagger Time has been calibrated. If you are unsure on how to do this, see the guide [here](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide). 
Some preliminary steps are listed here to make things simpler: 
- Create a symbolic link to the run data files within your own Ant directory so that you don't need to type out the path to the run files each time. Example: `ln -s /local/raid0/A2/rundata/2018-05_Pi0_TFF/` . 
- Open an E-Log window in your internet browser and search for "TaggEff" in the subject search bar to view all Tagging Efficiency files and determine which files are one set of Tagging Efficiencies.
# What is a Tagging Efficiency?
A Tagging Efficiency is a dedicated measurement in which the degree of photon polarization is measured. The beam current is turned down significantly, and the photon beam is then fired at a Pb glass detector. The Tagging Efficiency is a ratio of how many photons actually make it to the target and how many photons were produced in total (as most are collimated out). 
# Running the Physics class
One set of Tagging efficiency files contains 5 files: A first background, a PARA (parallel polarization), a PERP (perpendicular polarization), a Moeller, and a second background file. The first and second background files are taken without any beam present whatsoever, while the PARA, PERP, and Moeller files are taken with a very low current beam incident on a block of lead glass. A set can be distinguished by observing a first background, 3 of the beam files above it, and then a second background appearing one after the other in the E-Log, as seen in the image below. 

[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/Example2.png]]

 Verify the files in the E-Log you wish to process are in the directory of all run files. (to check ls <directory of rundata>). Over each file, run the following code :  `Ant -i  <directory of data files>/<desired file> -p ProcessTaggEff -s <current setup> -o <name of output file>.root` Note: Name your output files accordingly (i.e if you run this command over a PARA file, call the output file something like "PARA-18.root".)
 The letters before a file/physics class are defined as follows:
 - "-i" Input file
 - "-p" Physics class being ran over the input file
 - "-s" The detector setup used in the hall during the time this data was taken
 - "-o" The name of the output file (note the user is free to specify this)
 Once this command has been run over each of the five files in the Tagging Efficiency set, it is time to run the actual Tagging Efficiency program over the files.
 # Running the Program 
 The program Ant-makeTaggEff requires three files at one time: Both background files, and an active  beam file. The program takes the background data and subtracts it from the active beam files to provide an accurate Tagging Efficiency. Take the root files that were created from the previous step, and run the following over them: `Ant-makeTaggEff –-group <FIRST BACKGROUND FILE> <active beam file> <SECOND BACKGROUND FILE> -o <name of output file>.root`
 Note that this command is run only 3 times; once for each active beam file. One may put -n in the prompt as well if they do not wish to write the tagging efficiency to the calibration database. 
 # Creating the Plot 
 Open "root" from your terminal and open a TBrowser with the command "new TBrowser". Navigate to where the files were saved (likely in the same directory in which you were typing the commands). Find the three files in question select one. Open the histogram contained within that file. On the blank box with a drop down arrow, select the ”same” option, so that every subsequent histogram you plot will be plotted on the same canvas as the others. 
[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/Same%20Option.png]]

Open the other two histograms after selecting this option, and they will all be drawn on the same canvas. Note: Plotting Moeller first will format the y-axis such that it won’t include the PARA and PERP plots. This can be fixed, however it is easiest to simply plot either PARA or PERP first. 
 Select the ”View” option at the top of the Root Object Browser window, and then select ”Editor”. Click on each different set of data, and change the line colour so that each set of data is distinguishable from one another.

[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/View%20Editor.png]]
 
Verify that the plots are not abnormal. A typical finished Tagging Efficiency is shown below, with PARA in red, PERP
in blue, and Moeller in green.

[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/Coloring%20Data.png]]

# Possible Errors 
**Tagger Time not Calibrated**
If the Tagger Time was not properly calibrated, then the Tagging Efficiency is not valid. The first image is a Moeller plot generated without the Tagger Time calibration having first been run. The second is a proper Moeller plot. 

[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/Example%20Bad%20Moeller%20Plot.png]] [[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/ProperMoeller.png]]

If your Moeller plot looks like the first image, run the [Tagger Time Calibration](https://github.com/A2-Collaboration/ant/wiki/Calibrations-Guide).


**Error in Background file**
The following image is a histogram displaying a calibration being ran without a proper Background 2 file, followed by what this histogram should look like when a proper Background 2 file is present. 

[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/BG2%20Error.png]]
[[https://github.com/MichaelPerry2/Tagging-Efficiency-Images/blob/master/Correct%20.png]]

There is no fix to this problem, however if you come across an incorrect looking plot when going to edit them, this may be why. 





