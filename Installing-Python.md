I recommend you use "Anaconda" with Python version 2.7 - it's a couple of hundred Mb and can be downloaded from [Continuum Analytics](https://www.anaconda.com/distribution/#download-section).  I've seen an issue with its installation where the start menu is not created properly - see [[Anaconda menu workaround]].

To install nplab, we recommend first installing [Github for Windows](http://windows.github.com/)
You can either make your own account (best for PCs you use primarily) or log in as np-hera with the Hera password (best for lab PCs).  Then clone the `nplab` repository.

After cloning the repository, open a command prompt (windows+R then cmd) and change to the nplab directory (`cd Documents/Github/nplab`) then run `python setup.py develop`.  This will set the library up so that you can edit and update it through github.  You can also just download it as a zip file, extract and run `python setup.py install` to install it as a package - though it's updated frequently so I recommend the first method.

We also have issues with Spyder - you need to open preferences, pick "Console" and then "External Modules" and tick "Ignore API Errors" to get around Qt Version issues.

## Ocean Optics Spectrometers
For spectrometers we need the "seabreeze" library (more on that in the seabreeze.py file, in nplab/instrument/spectrometer), which you need to install.  See the [[Ocean Optics Spectrometers]] page.  NB there are important considerations if you also need to use Igor with the spectrometer on the same PC.

## Cameras
For cameras and the like we need "opencv", which is most easily installed using [Christof Gohlke's excellent binary packages](http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv)
This will download a "Wheel" file (.whl).  To install it, open a command prompt, and type:
`cd Downloads`  (or wherever it's been saved to)
`pip install <name>.whl`
Infinity cameras also need drivers, etc. from Lumenera - best is to install the [Infinity Capture](http://www.lumenera.com/support/downloads/microscopy-downloads.php#a) program.
You can install OpenCV on a mac easily using homebrew (tap homebrew/science), you can then link it to your anaconda installation by symlinking `cv2.so` into your site-packages directory (`<anaconda>/lib/python2.7/site-packages\`) 

## Traits, TraitsUI, etc.
We now need to install it - from a command prompt, type `conda install chaco`, which will install chaco (a graphing library), traits and traitsui.
You may need to install the [visual C++ libraries](http://www.microsoft.com/en-us/download/details.aspx?id=44266) first.  To enable nice GUIs, we need to use QT API version2:

* Go to the menu bar, Tools>Preferences
* Select "Console" then "External Modules" and choose Version 2 for the API in the PyQT section
* It can also help to select the "Ignore API errors" option.


## Serial
You need pyserial to access serial ports.  Open a windows command prompt (you can do this from within Spyder in the box on the bottom right, or choose "anaconda command prompt" from the anaconda folder in the start menu) and type:
`pip install pyserial`
This will install the necessary drivers, I don't think you should need to be an administrator to do this although some folk have said it didn't work for them unless they used a command prompt as administrator.