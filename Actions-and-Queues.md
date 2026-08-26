!! WORK IN PROGRESS !!

# Actions and Queues

Being able to create self-contained measurement routines or "actions" that can
then be used to build up a larger queue of actions is something most labs can
benefit from. This functionality is provided by NPLab as part of its (new)
`Action` infrastructure.

## The `Action` Abstract Base Class

NPLab provides what's known as an "abstract base class" called `Action`. This is
found in the `nplab.measurement.action` package. Being abstract means that it
has "missing parts" in the form of methods (functions) that are defined but have
no code in them. Therefore, in order to create an object of such a class, it
first needs to be extended and have its missing code filled in.

They also make use of a feature known as "generics". Specifically, an `Action`
class can also specify the data type used for its output data. In most
NP-related cases this will be an H5 object as we will see, but in general, a
placeholder label of `R` is used within the Action class to refer to whatever
this data type ends up being.

With this all in mind, let's go over the three "missing" methods that we need to
fill in ourselves:

1. `prepareData(...)`
2. `main(...)`
3. `finish(...)`

Included below are the declarations of these methods from the class file, along
with their docstring (i.e., code comment that explains what they do)

```python
@abstractmethod
def prepareData(self, name: str, description: str, data: R) -> R:
    '''The object returned by this method is what is given to the main, finish, error, and interrupted methods.
        It should therefore be used to prepare the data structure for the measurement. For instance, in a H5 structure
        this method is used to create a new group.'''
    ...


@abstractmethod
def main(self, data: R = None):
    '''The main method of this action. This is where one should put the code this action is meant to run'''
    ...


@abstractmethod
def finish(self, data: R = None):
    '''This method is always called after main() has finished, regardless of whether it finished successfully or not'''
    ...
```

### `prepareData`

This method is actually one you will likely not need to write yourself, as you
will likely make use of the `H5Action` class, which provides its own
implementation of this method. However, I include it here for completeness in
case you should need to extend directly from `Action` itself.

What this method does is it takes whatever object represents the current dataset
that is being written to, prepares it for the data it will receive from this
action, and then returns the dataset to be used by the method. As an example, if
the dataset is an H5 file, it would do the following:

1. Take the H5 object
2. Create a new group in the H5 object for the data of this action to be stored
   within
3. Return the newly created group object

As mentioned, this functionality (including relatively intelligent code designed
to safely name the new group) is automatically included in the `H5Action` class,
and thus if you extend that you will not have to worry about implementing this
yourself.

### `main`

This is the main method of the action, where whatever this action is supposed to
do is written. It takes one argument `data`, which represents the data object we
should write the output of this action to (if any). For instance, if this action
was meant to take a spectrum from a spectrometer and write it to the dataset,
this is where you write the code that takes the spectra and writes it to the
`data` object given as the first argument.

### `finish`

This method is the finisher; it runs after `main()` has finished, regardless of
whether it finished successfully or threw an exception. This is where you will
want to write code that does things like turn off voltage supplies etc. You may
also want to use it to do data cleanup and/or final writing.

For instance, if your action is meant to take data at high speed, you might not
want to write it directly to the `data` object in `main()` as that may slow it
down, but instead store it in a class variable. Then, in the `finish` method you
can write it all to the `data` object in one go (since the `finish()` method
gets passed the same `data` object as `main()`).

## Creating Your Own Action

You will want to create a class that extends from one of `H5Action` (if you want
it to write data to an H5 file), `SimpleAction` (if it's not going to generate
any data), or directly from `Action` if you are wanting to do something custom.

In our case, I shall assume we want to write to an H5 file.

### 1. Creating An Action Class

First things first, we should declare our class extending `H5Action`. Therefore,
we first need to make sure we have everything we need imported like so

```python
import h5py
from nplab.measurement.action import *
```

then we can declare our class. Let's say we want our action to take some spectra
using a spectrometer. Therefore, we shall call our class something like
`Spectra` like so

```python
import h5py
from nplab.measurement.action import *

class Spectra(H5Action):
    ...
```

We then want to give it a "constructor". This is the code that tells Python what
to do when we create an object from this class. In Python this is called the
`__init__` method. The `H5Action` class expects to be given two string
arguments. The first is the human-readable name of the action (in our case, this
will be something like "Take Spectra"), and the second being a user-definable
label for that specific instance of the action or a "description". Our class
that extends from `H5Action` must therefore pass these one when it is created.
The name is fixed by the type of measurement, while the description is set by
the user and passed to the object when it is created. Therefore, we will want to
create a constructor that takes just one argument (the description), then calls
the constructor of `H5Action`, specifying the name of our type of measurement
and passing on the description like so:

```python
from nplab.measurement.action import *

class Spectra(H5Action):
    
    def __init__(self, description: str):
        super(self).__init__("Take Spectra", description)

```

What this does, is it means when someone creates a `Spectra` object, they will
need to provide it with a `description` argument. It will then take this and
pass it on.

Now we need to add in the "missing" (abstract) methods `main()` and `finish()`.
These should both take the current h5 data group as their only argument (other
than the usual `self` reference Python requires of member methods). For now, we
shall leave them empty.

```python
import h5py
from nplab.measurement.action import *

class Spectra(H5Action):
    
    def __init__(self, description: str):
        super(self).__init__("Take Spectra", description)
    
    def main(self, data: h5py.Group):
        ...

    def finish(self, data: h5py.Group):
        ...

```

### 2. Defining Parameters

Now that we have our basic class, we can define the user-configurable parameters
for the action (i.e., what options we want the user to be able to specify). We
do this by defining `Parameter` properties in the class itself. This is done by
using the syntax.

```python
name = Parameter(name = "...", defaultValue = ...)
```

From this, it will be able to determine what type of parameter is required.
However, you may sometimes need to specify more information. For instance, you
can specify the type of input field required by additionally specifying `type`
and choosing one of the available enumerations under `Type.XXX`. For instance,
if we wanted the user to specify a voltage, but we want the input field to be
one for accepting scientific notation, one would write:

```python
voltage = Parameter(name = "Voltage [V]" defaultValue = 10e-3, type = Type.SCIENTIFIC)
```

Numerical parameters may also have limits imposed on them by specifying `range`:

```python
# Minimum 0 V, no limit on maximum
voltage = Parameter(name = "Voltage [V]", defaultValue = 10e-3, range=(0, None))

# No minimum, maximum 100 V
voltage = Parameter(name = "Voltage [V]", defaultValue = 10e-3, range=(None, 100))

# Minimum 0 V, maximum 100 V
voltage = Parameter(name = "Voltage [V]", defaultValue = 10e-3, range=(0, 100))
```

Furthermore, you may wish to limit what can be chosen to discrete options. To do
this, you need to specify the `options` like so

```python
direction = Parameter(name = "Direction", defaultValue = "FORWARDS", options = ["FORWARDS", "BACKWARDS", "BOTH"])
```

this will result in the input field being a drop-down list for the user to
select from.

For our case, we probably want the user to specify and integration time, how
many spectra to take, and how long to wait between taking each spectrum (in
milliseconds). Therefore we will add the following three parameters like so

```python
import h5py
from nplab.measurement.action import *

class Spectra(H5Action):

    iTime = Parameter(name = "Integration Time [s]", defaultValue = 1e-3, type = Type.SCIENTIFIC)
    count = Parameter(name = "Count", defaultValue = 1, range = (1, None))
    delay = Parameter(name = "Delay", defaultValue = 10, type = Type.TIME)
    
    def __init__(self, description: str):
        super(self).__init__("Take Spectra", description)
    
    def main(self, data: h5py.Group):
        ...

    def finish(self, data: h5py.Group):
        ...

```

When the user configures a measurement of this type, they will be presented with
a GUI based on the parameters we have specified here, allowing them to specify
their values completely graphically. Within the code of this class, you can then
access the values set by referring to these properties via `self`. For instance
`self.count` or `self.delay`.

### 3. Defining Instruments

The third thing to do is to define which instruments this action will need. This
is done much the same way as parameters, but by creating `Instrument` properties
instead. This is quite simply done by specifying three things: a name, the type
of instrument, and whether it is strictly required:

```python
name = Instrument(name = "...", type = ..., required = True/False)
```

In our example, we need a `Spectrometer`, but maybe we will optionally want to
let the user also specify a `Camera` for taking snapshots through a microscope
for each spectrum.

```python
import h5py
from nplab.measurement.action import *
from jisa.devices.spectrometer import Spectrometer
from jisa.devices.camera import Camera

class Spectra(H5Action):

    iTime = Parameter(name = "Integration Time [s]", defaultValue = 1e-3, type = Type.SCIENTIFIC)
    count = Parameter(name = "Count", defaultValue = 1, range = (1, None))
    delay = Parameter(name = "Delay", defaultValue = 10, type = Type.TIME)

    spectrometer = Instrument(name = "Spectrometer", type = Spectrometer, required = True)
    camera       = Instrument(name = "Camera", type = Camera, required = False)
    
    def __init__(self, description: str):
        super(self).__init__("Take Spectra", description)
    
    def main(self, data: h5py.Group):
        ...

    def finish(self, data: h5py.Group):
        ...
```

Just like with the `Parameter` properties, these instruments can then be
accessed within the methods of this class via `self`.

### 4. Writing the Main and Finish Methods

Now we have everything we need to write the main part of the action: `main()`.
In this method, we shall make use of the `Parameter` and `Instrument` values we
defined earlier by referencing them via `self`.

```python
import h5py
from nplab.measurement.action import *
from jisa.devices.spectrometer import Spectrometer
from jisa.devices.camera import Camera

class Spectra(H5Action):

    iTime = Parameter(name = "Integration Time [s]", defaultValue = 1e-3, type = Type.SCIENTIFIC)
    count = Parameter(name = "Count", defaultValue = 1, range = (1, None))
    delay = Parameter(name = "Delay", defaultValue = 10, type = Type.TIME)

    spectrometer = Instrument(name = "Spectrometer", type = Spectrometer, required = True)
    camera       = Instrument(name = "Camera", type = Camera, required = False)
    
    def __init__(self, description: str):
        super(self).__init__("Take Spectra", description)
    
    def main(self, data: h5py.Group):

        # Set the integration time
        self.spectrometer.setIntegrationTime(self.iTime)

        for i in range(self.count):

            # Emit a message to keep the user updated
            self.infoMessage("Taking spectrum %d..." % i)

            # Take a spectrum, then write it to the H5 group
            spec = self.spectrometer.getSpectrum()
            self.writeSpectrum(spec, data, "Spectrum %d" % i)

            if self.camera is not None:
                
                # If a camera is configured, take a picture and write it too
                frame = self.camera.getFrame()
                self.writeFrame(frame, data, "Snapshot %d" % i)

            # Wait the delay time before the next spectrum
            self.sleep(self.delay)


    def finish(self, data: h5py.Group):
        # Nothing to do here
        pass


```

To note are a handful a methods built into the `H5Action` class we extended from:

- `self.infoMessage(...)` allows us to provide the user with an update on the action's progress
  - Similar methods exist such as `warningMessage(...)` and `errorMessage(...)`
    for warnings and errors.
- `self.writeSpectrum(...)` takes a `Spectrum` object returned by a FastSpectrometer
  driver and writes it to the given H5 group under the given name.
- `self.writeFrame(...)` same as `writeSpectrum` but for `Frame` objects from
  FastCamera drivers
- `self.sleep(...)` causes the action to pause for the specified number of
  milliseconds. Important to use this and **not** `time.sleep` as this one can
  be interrupted in the event of the user pressing stop on the GUI.
- `self.checkpoint()` if you have no `self.sleep(...)` calls in your code, make
  sure to put a checkpoint at points in your code where it is safe for your code
  to end early. These calls basically check to see if the stop button has been
  pressed.

## Example: IV Curve

```python
import pyjisa.autoload
import numpy as np
import h5py

from nplab.measurement.action import *

from jisa.devices.meter  import IMeter, TMeter
from jisa.devices.source import VSource


class IVCurve(H5Action):

    # User-configurable parameters
    voltages = Parameter(name = "Voltages [V]", defaultValue = [0.0, 1.0, 2.0, 3.0], type = Type.AUTO)
    delay    = Parameter(name = "Delay Time",   defaultValue = 50,                   type = Type.TIME)
    autoOff  = Parameter(name = "Auto Off?",    defaultValue = True,                 type = Type.AUTO)

    # Required instruments
    vsource  = Instrument(name = "Voltage Source", type = VSource, required = True)
    imeter   = Instrument(name = "Ammeter",        type = IMeter,  required = True)

    # User can optionally specify a thermometer to use to record temperature data
    tmeter   = Instrument(name = "Thermometer",    type = TMeter,  required = False)

    # Constructor
    def __init__(self, description): 

        super().__init__("IV Curve", description)
        self.sweepData = None


    # Main method
    def main(self, data: h5py.Group):

        # Source the first voltage and switch on instruments
        self.vsource.setVoltage(self.voltages[0])
        self.vsource.turnOn()
        self.imeter.turnOn()

        # If we have a thermometer, switch it on as well
        if self.tmeter is not None:
            self.tmeter.turnOn()

        # Prepare an empty array to fill with data
        self.sweepData = np.zeros((len(self.voltages), 3))

        # Loop over each voltage specified by the user
        for (i, voltage) in enumerate(self.voltages):

            self.infoMessage("Sourcing %.02g V" % voltage)

            self.vsource.setVoltage(voltage)

            self.sleep(self.delay)

            # After setting the voltage and waiting the delay time, record measurements
            self.sweepData[i, 0] = voltage
            self.sweepData[i, 1] = self.imeter.getCurrent()

            # If there's no thermometer, just record NaN for the temeprature
            self.sweepData[i, 2] = self.tmeter.getTemperature() if self.tmeter is not None else np.nan


    # Finisher method / cleanup
    def finish(self, data: h5py.Group):

        # If data was recorded, now write it to the datafile
        if self.sweepData is not None:
            data.create_dataset("Sweep", data=self.sweepData)


        # If user wants us to turn off instruments automatically, then do so
        if self.autoOff:

            self.vsource.turnOff()
            self.imeter.turnOff()

            if self.tmeter is not None:
                self.tmeter.turnOff()
```

## Optional Methods

In addition to the `main()` and `finish()` methods we have seen here, you can
also further implement any of the `interrupted()` and `error()` methods should you wish
to. Their definitions are included below:

```python
def error(self, errors: List[Exception], data: R = None):
    '''This method is only called if the main() method finished in error (called before calling finish())'''
    ...


def interrupted(self, data: R = None):
    '''This method is only called in the main() method is interrupted before completion (called before finish())'''
    ...
```

These allow you to specify custom behaviour in the case of the action finishing
in error or being interrupted by the user pressing the stop button. They both
get handed the same `data` object as `main()` and `finish()`, but `error()`
additionally receives a list of all exceptions (`errors`) that were thrown.

This can be handy if there's some special protocol to follow if a given
procedure fails. Both of these will be called **before** the `finish()` method
in their respective use cases.