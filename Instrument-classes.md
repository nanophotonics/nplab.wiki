There are a number of considerations when writing a class to control a new instrument, for example:

## Don’t Reinvent the Wheel #
Standard functionality belongs in superclasses – e.g. generic methods for controlling a particular bus belong in a class for that bus – SerialInstrument, VISAInstrument, etc.  This means that instrument classes can be cleaner and don’t get bogged down in “boilerplate” code.  Similarly, functions corresponding to a class of instrument (stage, spectrometer, camera) are best handled in a superclass.  These superclasses should define standard methods for getting data and controlling the instrument, for example a spectrometer might have read_spectrum() and set_exposure().  The generic class should simply raise a NotImplementedError in its functions – they should always be reimplemented by subclasses.

## Don’t Rock the Boat #
Anything in the shared repository of core modules is meant for use by everyone – so if you’re writing code specific to your setup it doesn’t belong in the core module.  By all means share experiment scripts, but instrument classes mustn’t contain hard-coded serial ports, for example.  Auto-configuration is to be encouraged (e.g. using the SerialInstrument class to enumerate serial ports and find the right one for your instrument).

Subclasses allow you to easily change some of the functionality of a class while leaving the original file untouched – this is the best way to tweak something.  You can always incorporate the improvements upstream at a later date.

## Threading #
In order to have a nice responsive interface, it’s necessary to do some things in the background.  Too much threading is complicated, but anything that takes a substantial amount of time (i.e. more than half a second) should probably happen in the background so the user interface doesn’t stop responding.  If you’re doing an activity that locks up the instrument for that time, use a “lock” to prevent other functions from being called.  There are function decorators to do this in the standard `NPInstrument` class.
When running a long experiment, it’s important to give the user feedback on what’s happening, so you should make sure there’s some suitable output displayed in the console or similar.  An experiment class that makes this easy would be nice, and both Alan and Richard have made a start on this.

## Acquiring Data #
Typically, there are a number of ways to acquire data:
* Measure, process and display (temporarily) data – e.g. showing a referenced spectrum in live view.
* Measure and save to file (raw data + metadata) – e.g. when someone clicks the “save” button
* Measure and save into some other data structure – e.g. when taking a hyperspectral image with a spectrometer (I would strongly recommend using raw data here)
For each different type of data your instrument can produce, you should describe it with a noun.  There should be a function called `read_<noun>`.  This should take a reading and return the raw data.  There should be an argument called `metadata`.  If set to `True` (default should be `False`), you should return the raw reading and a dict of information as described in the saving data section.

If processed data is useful, create convenience methods that call `read_<noun>` and return processed data.  It often makes sense to have an optional argument (e.g. `<noun>`) so the method can be called on already-acquired data.