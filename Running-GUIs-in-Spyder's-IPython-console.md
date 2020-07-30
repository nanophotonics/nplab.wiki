A few of the labs are using spyder>2, where to use guis you had to run in external system console, however there is a way to use guis with an ipython console which helps with debugging quite a lot.

To do this, you need to change a setting in Spyder:
Tools>Preferences
![](https://files.slack.com/files-pri/T9A8CRXHP-FTW8C6JH2/1.png)
Then add %gui qt to the Run Run code lines in IPython console>Startup
![](https://files.slack.com/files-pri/T9A8CRXHP-FTHTYUT8A/2.png)
You also need to change the IPython consoles graphics backend to 'Automatic'.
Click apply, restart any consoles, and run!

However the gui generator can't generate its own ipython console if it's run from one. To facilitate this, I've added a 'terminal' keyword argument to GuiGenerator with a default of False. If you want a new terminal and are running in a python console, set this to True. This will preserve dock layouts that include a terminal.








