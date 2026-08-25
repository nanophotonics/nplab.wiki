!! WORK IN PROGRESS !!

# Actions and Queues

Being able to create self-contained measurement routines or "actions" that can then be used to build up a larger queue of actions is something most labs can benefit from. This functionality is provided by NPLab as part of its (new) `Action` infrastructure.

## The `Action` Abstract Base Class

NPLab provides what's known as an "abstract base class" called `Action`. This is found in the `nplab.measurement.action` package. Being abstract means that it has "missing parts" in the form of methods (functions) that are defined but have no code in them. Therefore, in order to create an object of such a class, it first needs to be extended and have its missing code filled in.

They also make use of a feature known as "generics". Specifically, an `Action` class can also specify the data type used for its output data. In most NP-related cases this will be an H5 object as we will see, but in general, a placeholder label of `R` is used within the Action class to refer to whatever this data type ends up being.

With this all in mind, let's go over the three "missing" methods that we need to fill in ourselves:

1. `prepareData(...)`
2. `main(...)`
3. `finish(...)`

Included below are the declarations of these methods from the class file, along with their docstring (i.e., code comment that explains what they do)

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

This method is actually one you will likely not need to write yourself, as you will likely make use of the `H5Action` class, which provides its own implementation of this method. However, I include it here for completeness in case you should need to extend directly from `Action` itself.

What this method does is it takes whatever object represents the current dataset that is being written to, prepares it for the data it will receive from this action, and then returns the dataset to be used by the method. As an example, if the dataset is an H5 file, it would do the following:

1. Take the H5 object
2. Create a new group in the H5 object for the data of this action to be stored within
3. Return the newly created group object

As mentioned, this functionality (including relatively intelligent code designed to safely name the new group) is automatically included in the `H5Action` class, and thus if you extend that you will not have to worry about implementing this yourself.

### `main`

This is the main method of the action, where whatever this action is supposed to do is written. It takes one argument `data`, which represents the data object we should write the output of this action to (if any). For instance, if this action was meant to take a spectrum from a spectrometer and write it to the dataset, this is where you write the code that takes the spectra and writes it to the `data` object given as the first argument.

### `finish`

This method is the finisher; it runs after `main()` has finished, regardless of whether it finished successfully or threw an exception. This is where you will want to write code that does things like turn off voltage supplies etc. You may also want to use it to do data cleanup and/or final writing.

For instance, if your action is meant to take data at high speed, you might not want to write it directly to the `data` object in `main()` as that may slow it down, but instead store it in a class variable. Then, in the `finish` method you can write it all to the `data` object in one go (since the `finish()` method gets passed the same `data` object as `main()`).