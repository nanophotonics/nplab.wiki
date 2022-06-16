With improvements to pip, installing via anaconda is overkill for installing python these days. This is how I've been doing it on lab PCs and new arrivals since 2020.
1. Remove all existing python installations. While not strictly necessary, this can sidestep potential issues later. 

2. Navigate to https://www.python.org/downloads/ and click the latest version.
Note: Newer versions may not have been tested, but should be backwards compatible. Issues can come from some packages not supporting python 3.x yet, this will become clear when installing the required packages later. Download the x64 windows installer(or relevant version)
![Screenshot 2022-06-16 154113](https://user-images.githubusercontent.com/43847943/174095438-2fed1db9-350a-4aaa-9290-189d7f874c60.jpg)

3. Run the setup wizard. NB: check the "add to path" checkbox.

![image](https://user-images.githubusercontent.com/43847943/174096514-140c6467-4bd9-4214-9eff-1cd39fe1bda8.png)

4. Open a command prompt (search 'cmd' on windows searchbar) and type in python. Check the version matches the one you meant to install!. If this doesn't work it's probably because you missed step 3.

![image](https://user-images.githubusercontent.com/43847943/174096823-4dcaf305-6491-4491-8126-d8ce9964fe3a.png)

Congratulations, you've installed python! 
Next we want to clone this repository, to take advantage of all the super cool code in here. 

5. Download github desktop https://desktop.github.com/ and install it.

6. Open the nplab repository homepage and click 'open with github desktop'. 
![image](https://user-images.githubusercontent.com/43847943/174103104-4f2e8dc7-acfc-4d3f-ad30-5e080c9b2a27.png)

Follow the prompts, and clone it in the default path (Documents/Github/).
Now to install some essential modules for using the h5 data browser, and spyder. 

7. Open a new command prompt (or type `exit() ` in the existing one), and type `pip install spyder h5py pyqtgraph numpy matplotlib scipy`. The last 3 aren't strictly necessary but you'll probably use them at some point. 

8. You should be able to open spyder in a new command prompt by typing `spyder`. We're going to use the PYTHONPATH manager to add nplab to, well, the python path. This lets you type `import nplab`, and import nplab. Otherwise python doesn't know where to look! Click the buttons circled below in order, adding the repository folder, and synchronizing it (so it works outside of spyder too). Note: make sure the path has only one 'nplab', **not** Documents/Github/nplab/nplab.
![image](https://user-images.githubusercontent.com/43847943/174100034-c6624512-c62b-4cc7-adfe-9d64d69c318c.png)

9. Navigate to a .h5 file of your choice, or use nplab/nplab/examples/example_h5.h5. Right click, select open with, scroll to the bottom of the options and choose 'look for another app on this pc'. Navigate to ...Documents\GitHub\nplab\nplab\ui\open_browser_cmd.bat and select it. 

![image](https://user-images.githubusercontent.com/43847943/174102666-93ab71a4-5e42-49d6-bd15-c78aac29af09.png)

I think that's everthing...

xoxo Eoin

