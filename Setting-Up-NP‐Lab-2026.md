# Setting Up NP-Lab (2026)

Times change, and as they do so do best practices.

This page serves as a guide to setting up an environment within which you can work with NP-Lab using Git, Python Environments, and VS Code Workspaces.

## Installing Prerequisites

### Git

The first thing to make sure you have installed is Git. Not the GitHub Desktop App, but the real thing itself. To see if you do, open a command line (search for "cmd" in the start menu if you're on Windows, or open a terminal if you're on Linux or Mac), type in 
```
git -v
```
and hit return. If git is installed you should get something that looks like:

```bash
> git -v
git version 2.43.0
```

If instead you get some sort of "not found" error message, then you don't have it installed. To install it, download it from here:

- **Windows**: https://git-scm.com/install/windows
- **MacOS**: https://git-scm.com/install/mac
- **Linux**: Use your system's package manager (e.g., `sudo apt install git`) (https://git-scm.com/install/linux)

When installing on Windows, you will be asked a lot of questions when installing --- just use the default option each time.

### Python

Next you should make sure you have the Python interpreter installed. Similar to git, you can check this by opening a command line and typing in 
```
python --version
```
This should give you something like

```bash
> python --version
Python 3.12.3
```

on some Linux systems you may have to type in `python3 --version`.

If you don't have it, then install it like so:

- **Windows**: Download the latest version (not the "Python install manager" unless you know what you're doing) from here: https://www.python.org/downloads/windows/
- **MacOS**: https://www.python.org/downloads/macos/
- **Linux**: Use your system package manager (e.g., `sudo apt install python3`)

### VS Code

Finally, we will want to use VS Code to act as our development environment. This can be installed a number of different ways.

- **Windows**: Open a command line and enter the command `winget install code`, or open the Microsoft Store and install from there. Alternatively, you can download an installer from the website: https://code.visualstudio.com/Download
- **MacOS**: AppStore or download from https://code.visualstudio.com/Download
- **Linux**: Install from your system package manager (e.g., `snap install code` or `flatpak install com.visualstudio.code`)

Once installed, open VS Code and do the following:

Press `ctrl`+`p` and copy/enter the following command into the popup:
```
ext install ms-python.python
```
This will install the Python extensions for VS Code that we will need for working with Python

Press `ctrl`+`p` again and copy/enter 
```
>workbench.action.openSettingsJson
```
This will open a window with your settings file for VS code in it. Delete everything in it, copy/paste the following into it, save it and close it:
```json
{
    "python.terminal.useEnvFile": true,
    "python.analysis.diagnosticSeverityOverrides": {
        "reportMissingModuleSource": "none"
    },
    "terminal.integrated.defaultProfile.windows": "Command Prompt"
}
```
This will make sure VS Code is configured in a way best-suited for our purposes.

## Housekeeping

Now is probably a good time to create a dedicated space somewhere on your computer for your programming projects if you don't already have one. I would recommend creating a "Projects" directory (folder) somewhere sensible like your home folder or Documents folder. Whatever your choice, do make sure it is somewhere local (not in ["the cloud"](https://static.wikia.nocookie.net/memepediadankmemes/images/0/01/297.jpg/revision/latest?cb=20180908193511) somewhere).

## VS Code Basics

VS Code is a (surprisingly) powerful tool, designed to make programming work more efficient and flexible. To do this it introduces a few concepts that we need to understand, however.

### Anatomy

<p align="center">
<img width="1275" alt="Screenshot_20260520_143300" src="https://github.com/user-attachments/assets/4c13fb83-56db-4d9a-a2bf-f3909de824c6" />
</p>

The main VS Code window has multiple important parts:

1. **Sidebar**. This contains icons that allow you to swap what is displayed on the left-hand side of the screen. In the above image, the "Explorer" icon is currently selected which allows one to browse what's in their current workspace as well as explore the outline of the currently active file.

2. **Workspace Explorer**. This lists all the files in your currently open workspace (or folder). From here you can browse, open, and manage your files. This is only visible when the "Explorer" icon is selected in the sidebar.

3. **Outline**. This is a list of all the important entities in your currently active file. For instance, if you have a python file open, it will show all the class, function, and variable declarations, allowing you to jump to them easily by clicking on them. This is only visible when the "Explorer" icon is selected in the sidebar.

4. **File(s)**. This is where your active file (i.e., currently open and focused) is shown. It's a text editor. Go wild.

5. **Tab Bar**. You can have multiple files open at once, each in their own tab. This is where those tabs are. Clicking them will allow you to switch between open files.

6. **Quick Action Bar**. This allows you to quickly search for files, commands, and settings. It's a catch-all solution to finding pretty much anything within the program.

### Workspaces

The first concept to understand is that of the "Workspace". This is similar in idea to a "Project" in other, similar software. Your current workspace is the environment within which you are currently working, combining all the files you need with project-specific configurations and such. Unlike Spyder, where one is only able to configure these things globally, VS Code allows you to switch between different workspaces, allowing you to work on multiple projects without them interfering with each other. This guide will therefore show you how to setup workspaces that include the np-lab code and its corresponding python environment.

VS Code offers two ways to define your workspace. The first is just by opening a single folder. VS Code then treats this folder as a workspace and will store various workspace-specific settings etc within a .vscode folder within this folder. To open a folder as a workspace, go to "File" > "Open Folder...". Doing so will make the contents of the folder appear in the explorer sidebar and switch you to whatever environment has been configured within that folder for VS Code to use.

The more complex way is by creating a workspace file that defines the workspace. This allows one to have a workspace where multiple folders are open at once. For instance, you may want a folder open for your current project, but for your workspace to also include your local copy of NP-Lab in a separate folder. To create a workspace file, go to "File" > "Save Workspace As..." and choose a file to save it to. To reopen a previously defined workspace, go to "File" > "Open Workspace from File...". Within a workspace, you can add extra folders by going to "File" > "Add Folder to Workspace...".

### The Quick-Access Bar

Everything in VS Code can be accessed via the quick-access bar (the search-bar-like thing at the top of the window). You can activate it by clicking on it, or by pressing `ctrl`+`p`. By default, the search window that opens will search for files matching your search pattern. However, by instead pressing `ctrl`+`shift`+`p` it will open the bar with a `>` already in the search box (or you can open it normally and type the `>` in yourself). With this character at the start of the text, it will instead operate in "command mode", allowing you to search and activate different commands/actions that VS Code can perform.

<p align="center">
<img width="623" alt="Screenshot_20260520_142623" src="https://github.com/user-attachments/assets/9f44774a-7c37-4f96-9858-2120173183e2" />
</p>

So, if you're ever at a loss as to how to get VS Code to do something, just try pressing `ctrl`+`shift`+`p` and searching for what you want it to do.

## Cloning NP-Lab from GitHub

In VS Code, you should have a window that looks like the following. If so, just click the "Clone Git Repository..." option.

<p align="center">
<img width="800" alt="Screenshot_20260520_124335-1" src="https://github.com/user-attachments/assets/b5b18c5b-f5c2-4807-9370-67b6a32eb6b4" />
</p>

If you don't have this screen, then go to "File" > "Close Workspace" or "Close Folder", then you should see it.

In the command window that pops up, select "Clone from GitHub"

<p align="center">
<img width="630" alt="Screenshot_20260520_124710" src="https://github.com/user-attachments/assets/c410e5cc-26c8-4e11-8146-24116ff57435" />
</p>

After this it may ask you to log in to GitHub, _do it_. Then you should be able to find the NP-Lab repository by searching for `nanophotonics/nplab`

<p align="center">
<img width="630" alt="Screenshot_20260520_134858" src="https://github.com/user-attachments/assets/37a54403-94be-4df9-be1f-5c1584cc12bb" />
</p>

You should then be given a choice of where to clone np-lab to. Choose your "Projects" directory as we talked about previously. It should then download a copy of NP-Lab into an "nplab" directory within your projects directory (i.e., you don't need to create the nplab folder yourself, it will do it itself).

Once this has finished, VS code will offer to open it for you. Do so, and make sure to tell VS Code that you trust it when it asks.

## Creating a Python Virtual Environment

The next step is to create a virtual environment for your code to work within. This is a means of making sure the python packages we install for NP-Lab don't interfere with other python projects and/or applications installed on your system that use python.

Thankfully, VS Code makes this very simple. With the NP-Lab folder that we just cloned into open, open up a python file (any will do). For instance, you can just open the "setup.py" file in the root of the folder. Then, in the bottom-right of the window there should be a little widget that shows you which python environment is currently in use. It will most likely just say something like "Python 3.xx.x" currently.

<p align="center">
<img width="1275" alt="Screenshot_20260520_150211" src="https://github.com/user-attachments/assets/7712d18d-9ef1-4bee-8993-cd1858e28cdf" />
</p>

Clicking this will open a quick-access window/menu at the top that allows you to select a different environment. In this list, select "Create Virtual Environment..."

<p align="center">
<img width="636" alt="Screenshot_20260520_150539" src="https://github.com/user-attachments/assets/736c028c-846f-4894-afe1-49287829fc28" />
</p>

then "venv":

<p align="center">
<img width="636" alt="Screenshot_20260520_150629" src="https://github.com/user-attachments/assets/61f1b4b5-a8df-4ecd-beef-c70ebedb6788" />
</p>

then "Quick Create":

<p align="center">
<img width="636" alt="Screenshot_20260520_150656" src="https://github.com/user-attachments/assets/f55b13e6-dc35-4a9a-b7bf-703431ab6546" />
</p>

This will automatically create a new virtual environment for you, and should also automatically install all the python packages that NP-Lab requires. The following popups should appear at the bottom-right of the window:

<p align="center">
<img width="465" height="180" alt="Screenshot_20260520_141409" src="https://github.com/user-attachments/assets/7d795e78-5dc5-48b9-a87d-5ec9a66a7e19" />
</p>

This may take a while because VS Code needs to install quite a few python packages for NP-Lab to function properly. The python widget at the bottom should now say ".venv" thus indicating that we have successfully created and switched to our new virtual environment. You should also be able to see the ".venv" folder that has been created where the virtual environment and all its packages are stored.

<p align="center">
<img width="1275" alt="Screenshot_20260520_151306-1" src="https://github.com/user-attachments/assets/0ca64a15-f385-4bed-8dfc-57a956a7fdab" />
</p>

If your intention is to work directly on NP-Lab (i.e., bug fixing, creating new drivers etc), then this should be sufficient. Any time you wish to do so, just make sure you open the NP-Lab folder in VS Code ("File" > "Open Folder...") and the workspace should restore itself to this configuration.

## Creating Projects

If your intention is to create something using NP-Lab (for instance, as one would do on a lab PC), then you will want to create a new workspace for this that links into NP-Lab. To do this, create a new folder for your new workspace in your projects directory. If this is on a Lab/Shared PC, you may want to name this folder as your CRSid. Now, open it with VS code ("File" > "Open Folder...") and tell VS Code to trust it if it asks.

Next, to tell our environment that we want to include both this folder and the NP-Lab folder when running python code, we need to create an "environment file". To do this, in the explorer sidebar, create a new file and name it `.env`. In this file, we can define what we want the `PYTHONPATH` (i.e., the places python will look for libraries/code/etc) to be both our current folder and the NP-Lab folder.

On Windows this will look something like:

```env
PYTHONPATH=./;C:\Users\UserName\Documents\Projects\nplab
```

where `./` is shorthand for "the folder we are currently in", and `C:\Users\UserName\Documents\Projects\nplab` is the path to the nplab folder (replace this with whatever the actual path is on your computer). On Windows, `;` is used to separate the paths.

On MacOS or Linux it will look more like:

```env
PYTHONPATH=./:/home/username/Projects/nplab
```

the difference being that a `:` is used as the separator on such systems rather than `;`.

<p align="center">
<img width="1275" alt="Screenshot_20260520_152440" src="https://github.com/user-attachments/assets/540e539f-20f9-41ab-9b78-6ac8ebce4e9e" />
</p>

Next, we want to add the nplab folder to our workspace so we can easily access it from the sidebar. To do this, go to "File" > "Add Folder to Workspace...", navigate to the nplab folder and choose it. Then we can save our workspace to a file by going to "File" > "Save Workspace to File..." and saving it in our project folder.

Your window should now look something like so

<p align="center">
<img width="1275" alt="Screenshot_20260520_152710" src="https://github.com/user-attachments/assets/11de1a31-2f7b-4e83-8459-b8172f72997b" />
</p>

where we have our current "project" within the folder we created, in my example above the "waw31" folder, and the NP-Lab folder included under "nplab". Therefore, we will create our project code in the former with the latter being present mostly for reference if we need to try and find where something is within NP-Lab.

Finally, we just need to tell this new workspace to use our virtual environment we created in the NP-Lab folder. The easiest way to do this is to create a new python script, and select the python widget in the bottom-right like we did before.

<p align="center">
<img width="1275" alt="Screenshot_20260520_152908" src="https://github.com/user-attachments/assets/0b06022d-ed62-40f0-8fd7-4c25fb8840a7" />
</p>

This time, because there's multiple python projects in the workspace, you need to make sure to select them both by ticking them:

<p align="center">
<img width="612" alt="Screenshot_20260520_153002" src="https://github.com/user-attachments/assets/845e2a9d-418c-437f-8311-c82b0ac46816" />
</p>

then select the already-existing `.venv` environment that it should automatically detect from the NP-Lab folder:

<p align="center">
<img width="612" alt="Screenshot_20260520_153104" src="https://github.com/user-attachments/assets/4be1069c-e0e8-435c-b7bc-7dc152631999" />
</p>

and that's it! You're good to go.

Give it a spin with some code that uses NP-Lab, and hit the "Play" button in the top-right to run it. This will open a terminal at the bottom of the window in which the python code will run. For example, some code to open an HDF5 file in the NP-Lab H5 browser:

<p align="center">
<img width="1275" alt="Screenshot_20260520_153514-1" src="https://github.com/user-attachments/assets/84a22ea4-15ee-4ec6-a6eb-3ad8c50d1eac" />
<img width="1186" alt="Screenshot_20260520_153721" src="https://github.com/user-attachments/assets/bb25c337-ce31-4acc-a8fa-72733c8a736f" />
</p>


