# Documenting your code
Your code will quickly become useless to everyone else, and in time to you, if you don't document it.  For your code to be useful in the library, you need to do the following as an *absolute minimum*:
* Use sensible, descriptive function and argument names.  Avoid unnecessary abbreviations and don't be afraid to make your code a little longer for the sake of readability.  For example:
  - ``plot_graph_with_reference_and_background(spectrum, wavelengths, reference, background)`` is good
  - ``plt_rab(spec, wl, ref, bg)`` is much harder to read
* Include a docstring as the first line of every function.  This is just a string constant (usually triple-quoted so you can use multiple lines).  The first line of the docstring should briefly describe the function.  If you need to explain further (and you usually will) leave a blank line and continue.  Describing arguments and return value is very helpful.  Example:

        def plot_graph_with_reference_and_background(spectrum, wavelengths, reference, background):
            """Plot a spectrum, applying a reference and background-subtraction.
            
            Arguments:
            spectrum: np.ndarray
                An array representing the raw spectrum, as taken from the spectrometer.
            wavelengths: np.ndarray
                An array with the wavelength for each pixel in nm.
            reference: np.ndarray
                The spectrum taken as a "white" reference, usually from a diffuser.  Note that this
                is assumed not to be background-subtracted.
            background: np.ndarray
                The values read by the spectrometer in darkness.
        
            The values actually plotted will be (spectrum - background)/(reference - background)
            """"
            actual plotting code

Additionally, use descriptive variable names so it's easy to see what's what, and add comments in the code where they are needed to understand what's going on.  Comments every line are not needed, but if you do something complicated or non-obvious, it helps to mention why.

Python's whitespace-sensitive nature means that indenting your code is not optional.  However, there's a few more points of style that are generally adhered to in good Python code.  The [PEP8](http://www.python.org/dev/peps/pep-0008/) describes the basic conventions, and [PEP-287](http://www.python.org/dev/peps/pep-0287/) gives some ways to format things nicely. A good description of this style can be found in the [NumPy style guide](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt#method-docstrings) with a different and much more exhaustively defined set of conventions in [Google's Python style guide](http://google.github.io/styleguide/pyguide.html). 

Docstrings in particular become more readable when written in a consistent style. Personally, I like the numpy style.  Both the numpy and Google docstring styles are handled by the sphinx compiler to create nplab documentation, and you will find both in the library. An [in-depth example of the Google style](http://sphinxcontrib-napoleon.readthedocs.org/en/latest/example_google.html) is available.

To summarise the suggestions:
* Indentations should be four spaces (not tabs).  Most editors can be set up to do this automatically.
* Try to avoid long lines (recommended maximum is 79 characters, though this is the guideline I flout most often...).  Use implicit line continuation (i.e. inside a bracket) rather than simply a slash at the end of the line.
* Separate top-level functions and classes by two blank lines.  Separate methods within a class using one blank line.
* Avoid using ``from <module> import *`` as this makes it hard to see where things come from.  ``from <module> import <thing1>, <thing2>`` is fine, because that makes it clear what you've imported.
* Import things at the top of the file unless there's a very good reason not to, and put one import per line.
* Avoid pointless whitespace (e.g. between a function and its arguments or before a comma) but do use spaces to avoid your code being too dense (e.g. too much space: "foo ( x , y , z )", just right: "foo(x, y, z)", not enough: "foo(x,y,z)").

# Building the documentation
In order to view the documentation in nplab that's been written using the above conventions, you need to build the documentation.  We need the sphinx_rtd_theme package, so install this with pip:
`pip install sphinx_rtd_theme`
The batch file `make_docs.bat` should build the documentation.  This does two main things:
* Auto-generate Markdown/Restructured Text documentation from the Python source code (`sphinx-apidoc -f -o ./docs ./nplab`)
* Build this into HTML documentation (`docs\make html`) and PDF (`docs\make latexpdf`)
The resulting documentation will then be in the folder `docs\_build\html` or `docs\_build\latex` depending on whether you want the HTML or Latex (->PDF) versions.