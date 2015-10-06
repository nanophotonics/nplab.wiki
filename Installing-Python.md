Recommendation: use "Anaconda" version 2 - download and install (it's quite a few Mb)
https://store.continuum.io/cshop/anaconda/

##Ocean Optics Spectrometers
For spectrometers we need the "seabreeze" library (more on that at OO Spectrometer Driver):
http://downloads.oceanoptics.com/OEM/

##Cameras
For cameras and the like we need "opencv":
http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv
This will download a .whl file.  To install it, open a command prompt, and type:
Cd Downloads  (or wherever it's been saved to)
Pip install <name>.whl
Infinity cameras also need their own software, from here:
http://www.lumenera.com/support/downloads/microscopy-downloads.php#a

##TraitsUI
We now need to install it - from a command prompt, type "conda install chaco", which will install chaco (graphing library), traits and traitsui.
You may need to install the visual C++ libraries here:
http://www.microsoft.com/en-us/download/details.aspx?id=44266
To enable nice GUIs, we need to use QT API version2:
Go to the menu bar, Tools>Preferences
Select "Console" then "External Modules" and choose Version 2 for the API in the PyQT section


##Serial
You need pyserial to access serial ports.  Open a windows command prompt (you can do this from within Spyder in the box on the bottom right, or choose "anaconda command prompt" from the anaconda folder in the start menu) and type:
pip install pyserial
This will install the necessary drivers, I don't think you need to be an administrator to do this.
