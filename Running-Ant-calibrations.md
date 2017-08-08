# Ant calibrations

A calibration module, in general, consists of three parts: 
  * A physics class which produces histograms for each detector channel (usually a 2D histogram)
  * A GUI displaying the histograms channelwise and inferring calibration parameters
  * A reconstruction hook applying the calibration parameters during reconstruction

The calibration module is supported by the calibration data manager, which uses a file-based database to load/store calibration parameters. All calibrations for a beam-time (or some chunk of data to be analysed) are configured by the Setup living in ExpConfig.

## Running a time calibration

Supposing you've setup Ant with the experimental configuration for your beam-time, you can calubration CB timing peak positions as follows.

  
