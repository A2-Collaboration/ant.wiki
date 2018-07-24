First a word of caution: Ant is not the standard ROOT C Macro Code kind of framework you might be familiar with, but rather avails itself of the advantages of the object-orientated way and coding patterns C++ offers. You can still write your own Physics class in the old-fashioned C Macro style. But if you want to dig a bit deeper to understand methods you're using or how the heck Ant works, be aware that you will encounter C++ code utilizing the `std` library, lots of new concepts introduced with C++11, as well as (depending on how far you go) heavy use of `template`s and generics.

## Main Layout

If you've not been deterred from dealing with Ant yet, let's start with the main structure a typical Physics class provides you with. The base class every Physics class is based on is defined in [analysis/physics/Physics.h](https://github.com/A2-Collaboration/ant/blob/master/src/analysis/physics/Physics.h#L30). It implements a default constructor and destructor, as well as some `virtual void` methods you're supposed to implement in your own derived Physics class. The `Finish()` and `ShowResult()` methods are optional and you do not have to implement them if you don't need them or want to. `ProcessEvent()` on the other hand is mandatory. This is the main method you work in which loops over every single event reconstructed from the files provided. More on this later.

## Creating your own Physics Class

In order to create your own Physics class, you should first choose an appropriate name which ideally involves briefly what you're going to do. To get an idea of which name to choose, you can have a look at the various files living in [analysis/physics](https://github.com/A2-Collaboration/ant/tree/master/src/analysis/physics) and its subfolders. If you just want to play around or do not know where to put it, you can also just create a folder with your name in [scratch](https://github.com/A2-Collaboration/ant/tree/master/src/analysis/physics/scratch) and place everything in there.

If you chose a good name, e.g. Tutorial, you start to write your Physics class by creating the needed header and C++ files, in this case `Tutorial.h` and `Tutorial.cc`. We start with the header file, `Tutorial.h`. In there you start with `#pragma once`, a different way of writing [#include guards](https://en.wikipedia.org/wiki/Include_guard) where you don't have to do anything else like `#ifndef TUTORIAL_H` and so on. You `#include "physics/Physics.h"`, the base physics class, as well. In Ant, namespaces are used quite often to group classes in a (more or less) logical way. The physics classes live in `ant::analysis::physics`, hence we create it:
```
namespace ant {
namespace analysis {
namespace physics {
```

Followed by this we derive our own class from the base class included earlier. The minimal things needed look like this:
```
class Tutorial : public Physics {
public:
    Tutorial(const std::string& name, OptionsPtr opts);
    virtual void ProcessEvent(const TEvent& event, manager_t& manager) override;
private:
    TH1D* h_nClusters;
};
```
The first line we derive our own class. Next in the `public:` section goes the constructor and the only method provided by `Physics` we need to implement to run our own Physics, `ProcessEvent()`. We mark this method with the keyword `override` in the end to explicitely tell the compiler we rewrite this method. The other ones mentioned earlier are not really necessary and as long as we do not declare them, the parent methods are used. Following at the end I just declared a 1D histogram to indicate where you might want to put those declarations.

Last but not least we close the nested namespace we opened previously by adding `}}}` at the end. That's all we need in our header file to start with our own Physics class.

## How to Physics

Now that we created our header file `Tutorial.h`, we can start writing our `Tutorial.cc` file which contains all the interesting stuff we want to do with the events provided by Ant. A minimal set of instructions our `Tutorial.cc` needs to contain is the following:
```
#include "Tutorial.h"

using namespace std;
using namespace ant;
using namespace ant::analysis;
using namespace ant::analysis::physics;

Tutorial::Tutorial(const string& name, OptionsPtr opts) :
    Physics(name, opts)
{
}

void Tutorial::ProcessEvent(const TEvent& event, manager_t&)
{
    // the physics will happen here
}

AUTO_REGISTER_PHYSICS(Tutorial)
```
A short breakdown of what is done: First we include the header file we created. Followed by that we tell the compiler which namespaces we want to use. That's not really necessary, but might turn out pretty convenient if you can just write `cout << "some output" << endl;` instead of `std::cout << "some output" << std::endl;` or calling classes and/or methods directly by their name like `run_method()` or `SomePhysicsClass()` instead of prepending `ant::analysis::physics` all the time. Programmers and Physicists are lazy. Once this is done, we start implementing the two methods we defined in the header file: the contructor and `ProcessEvent()`. In the constructor we do not do anything so far, we just pass the name and the options to the base class to handle some stuff for us, like setting the name of our class and check for some options. The way the information is passed to the base class with calling the constructor after the colon of our own constructor is called [member initializer list](https://en.cppreference.com/w/cpp/language/initializer_list). It's just a faster way of initializing the base class compared to something like `Tutorial::Turorial(const string& name, OptionsPtr opts) { Physics(name, opts); }` and is used nearly everywhere within Ant.

Before we get to the interesting part, let's quickly cover the last part, `AUTO_REGISTER_PHYSICS(Tutorial)`. This is some macro we call at the end of the Physics class which registers the class in Ant. This means you can invoke your physics class by calling `Ant -p Tutorial` without further ado, and it's listed in the Ant help dialogue (`Ant -h`).

Now to the most interesting part: `ProcessEvent()`. Ant basically loops over all events in the provided file, reconstructs the raw information, applies calibration constants and corrections, and fills the information in the [`TEvent` structure](https://github.com/A2-Collaboration/ant/blob/master/src/tree/TEvent.h). This is basically just a container to group the [`TEventData` structures](https://github.com/A2-Collaboration/ant/blob/master/src/tree/TEventData.h) which hold all the information you want to access. There's one called `MCTrue` which contains the generated information from your event generator, the not yet simulated event information before they're passed to [a2geant](https://github.com/A2-Collaboration/a2geant). The other and probably more interesting one is called `Reconstructed` and contains all information Ant could reconstruct from the raw information, either from a raw data file or the simulated output of Geant.

To get an idea of what is stored and how, you might want to look at the header file of `TEventData`. A nice way to navigate the files and learn more of the structures or objects you encounter, is by using QtCreator (the suggested way to use Ant and explained in [How to Install](https://github.com/A2-Collaboration/ant/wiki/How-to-Install)) and navigate to the corresponding source files to learn what they contain.
In there you find a thing called `TID`. This is the event identifier and should be unique for all events you see, a neat way to identify single events in Ant if you need to. You find a vector `DetectorReadHits` which stores the raw hit information read from file as well as the decoded and calibrated values for each detector hit. `TaggerHits` stores all the individual Tagger hits recorded during an event. The Trigger conditions can be accessed as well as all reconstructed `Clusters` in all detectors and `Candidates`, already matched cluster information from the different detectors to group for example a CB cluster with a matching PID hit. Click through the different classes to learn more about what's stored and how to access it.

### Event Loop

Since we covered the basics now, we'll have a look at how to actually loop over the events and get information you might want to retrieve. One of the core parts in your event loop will probably be a loop over all Tagger hits. Tagger hits are stored in the `Reconstructed` part of the event, and in there in the `TaggerHits` vector. Let's say you want to first get an idea of how the Tagger timing distribution looks like. For this we first need a histogram to store the timing information. We declare it in the header file in the `private:` section like mentioned earlier. Let's call it `TH1D* h_TaggerTime;`. Because declaring histograms is always similar in ROOT and if you want to store them in a file, maybe in different directories, some of the boring part is abstracted away in a helper class called `HistogramFactory`. If you have a look at the base physics class, you find it declared with the name [`HistFac`](https://github.com/A2-Collaboration/ant/blob/master/src/analysis/physics/Physics.h#L35). This histogram factory manages all your histograms and takes care of writing them to the output file you specified when calling Ant. We have to initialize the declared histogram pointer before the events are processed, so we go to the still empty constructor and fill it:
```
Tutorial::Tutorial(const string& name, OptionsPtr opts) :
    Physics(name, opts)
{
    const BinSettings tagger_time_bins(2000, -200, 200);

    h_TaggerTime = HistFac.makeTH1D("Tagger Time",     // title
                                    "t [ns]", "#",     // xlabel, ylabel
                                    tagger_time_bins,  // our binnings
                                    "h_TaggerTime"     // ROOT object name, auto-generated if omitted
                                    );
}
```

We prepared the histogram now, so let's get back to our `ProcessEvent()` and loop over all Tagger hits:
```
void Tutorial::ProcessEvent(const TEvent& event, manager_t&)
{
    for (const auto& taggerhit : event.Reconstructed().TaggerHits) {
        h_TaggerTime->Fill(taggerhit.Time);
    }
}
```

That's all to loop over the reconstructed Tagger hits and fill a histogram to get the timing distribution.

Remember the pointer we declared in the beginning, the histogram `h_nClusters`? Why not try to fill this information. Since the pointer for the histogram is declared already, we initialize it in the constructor, like the Tagger timing histogram.
```
h_nClusters = HistFac.makeTH1D("Number of Clusters", "nClusters", "#", BinSettings(15), "h_nClusters");
```
If you call the class `BinSettings` with only one argument, it's basically the same as calling `BinSettings(15, 1, 15)`. Just a neat way to write shorter code if you want to count something. As the number of clusters is independent from the Tagger hits, we fill the histogram outside the Tagger loop we implemented before. To fill in the amount of clusters, you have to add the following line before or after the loop:
```
h_nClusters->Fill(event.Reconstructed().Clusters.size());
```

### Show histograms after finishing a file

What Ant does right now if you run the Tutorial Physics class as described so far is to loop over all events, fill two histograms, write the histograms to a file once finished, and exit to a interactive ROOT shell where you can browse the file with a `TBrowser`. If Ant should show you the filled histograms once its finished, the method `ShowResult()` is what you're looking for. To use it, we first indicate in our header file right after our `ProcessEvent()` declaration that we rewrite the `ShowResult()` method:
```
virtual void ShowResult() override;
```
In the `Tutorial.cc` file, we can add the newly declared method and use an Ant class called `canvas` (a wrapper around `TCanvas`) to show the two histograms we implemented:
```
void Tutorial::ShowResult()
{
    ant::canvas(GetName()+": Basic plots")
            << h_TaggerTime
            << h_nClusters
            << endc; // actually draws the canvas
}
```

If we run Ant again after adding this method and recompiling it, a `TCanvas` with the name "Tutorial: Basic plots" will show up after the file is processed, consisting of the two histograms.

### Take advantage of Ant's builtin features

plot/PromptRandomHist
utils/TriggerSimulation