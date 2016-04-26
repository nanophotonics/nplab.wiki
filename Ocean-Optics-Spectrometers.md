Python can easily use the "SeaBreeze" driver to access OO spectrometers.  This is **not** the  same as the Java-based OmniDriver framework used by our Igor XOP.  

## Installing SeaBreeze
The SeaBreeze driver lives here: http://downloads.oceanoptics.com/OEM/ but the Windows installer packages are hard to find - so we also keep a copy on our server at `R:\0-SHARED\Equipment\Spectrometer\Ocean Optics`.  Take care to choose the correct version (32- or 64-bit) or it won't work for you - I suggest on  64 bit computers you use 64 bit python and 64 bit SeaBreeze, on 32-bit computers obviously  both should be 32 bit.  32-bit python on 64-bit Windows is possible but I'm not sure why you'd want to do it.  Perhaps you could add a note here if you set the spectrometers up on such a system.

## The Driver Shuffle
Once it's downloaded, you may need to reassociate the spectrometer with the SeaBreeze  drivers: open Device Manager (from Control Panel -> System -> left-hand link bar)
Find the spectrometer (probably under "Other Devices" or "Ocean Optics Devices") right-click and choose "Update Driver Software...".

In the wizard that opens up, select "Browse my computer for driver software" then enter
C:\Program Files\Ocean Optics\SeaBreeze\Drivers
Leave the "include subfolders" box checked.  Click OK and it should find a new driver.
You'll know it's worked because the spectrometer should now be listed with (WinUSB) by its name:

Unfortunately it will not appear in Igor after doing this - you need to repeat the process but instead select 
C:\Program Files\Ocean Optics\OmniDriver\Drivers
This will reassociate it with the OmniDriver package used by Igor.

If this doesn't work you might need to manually force the right version - instead of entering a location and letting Windows search for the right version, you need to say "select from list", pick "all devices", and then (while it's thinking) click "have disk".  You can then select the right driver from the relevant folder (see above).

There is a version of this guide with screenshots in our
[IT Notebook](onenote:///O:\0-Shared\IT%20Notebook\Python.one#OO%20Spectrometer%20Driver&section-id={66689375-2D6A-47F4-A128-B10FAB5EA14E}&page-id={3AE432A5-0F3F-43F5-9982-81EFB4A6AFD8}&end)
onenote:///O:\0-Shared\IT%20Notebook\Python.one#OO%20Spectrometer%20Driver&section-id={66689375-2D6A-47F4-A128-B10FAB5EA14E}&page-id={3AE432A5-0F3F-43F5-9982-81EFB4A6AFD8}&end

See also https://oceanoptics.com/api/seabreeze/ Appendix B for a more technical explanation
