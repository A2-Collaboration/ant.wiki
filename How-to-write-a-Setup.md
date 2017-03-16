As generically written physics analysis need additional information about a beamtime, such information is handled in Ant as so-called Setups. They implement the `ant::ExpConfig::Setup` interface and are kept within a SetupRegistry for easy access at run-time. Each setup serves the following needs for Reconstruct and Analysis:

* Specify detectors the experimental setup consists of. Reconstruct for example fetches clustering information from that, or physics classes can ask for the number of channels of specific detectors (if it's present at all).
* Specify calibrations, which turn the raw data into useful information for physics classes
  * Basic time and energy calibrations typically use a Converter
* Get general information about the beamtime, such as reasonable timing windows for prompt-random subtraction
* Implement `bool Matches(const TID&)` which provides auto-detection of Setups for given input files

Most of the basic functionality is already implemented in `ant::expconfig::Setup` (note the difference in capitalization, the sorry for the nested class and namespace confusion), which provides in addition:

* Tell unpackers how to treat raw data by implementing the interfaces such as `ant::unpacker::UnpackerAcquConfig`
* Provide basic methods to keep detectors and calibrations (and in general Reconstruct hooks).
