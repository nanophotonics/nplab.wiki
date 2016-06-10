Anaconda has a race condition in its installation that can lead to the start menu entries not being created properly.  This causes an error to be displayed during installation, and it's missing from the start menu.  It is, however, fixable:

* Open a command prompt (ideally as administrator)
* type `conda install menuinst` and hit enter (you will see some progress text).  You may need to hit enter again to confirm the update.
* type `pythonw "C:\Anaconda2\Lib\_nsis.py" mkmenus`.  If you're not running as administrator, you'll be prompted to grant it permission to change the PC a few times - allow this.

The `conda` command may not be necessary, but it doesn't hurt.  After this, assuming it's gone smoothly, your start menu should have the relevant things in it.