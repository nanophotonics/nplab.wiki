# Using GitHub for `nplab`
Typically, we use the version of nplab in the "master" branch as our current working version - this will be in use by a lot of people, so it's important that we don't break code in the master branch.  If all you are doing is using the library (and not contributing code) the simple recipe is:

1. Sign up for GitHub and get someone to add you to the nano photonics organisation
2. Download [GitHub for Windows](http://windows.github.com/)
3. Clone the nplab repository
4. Open a command prompt as administrator and switch to the nplab directory (`cd Documents\GitHub\nplab`).
5. Type `python setup.py develop` and press enter

This will use the current version of the library with Python, and you can easily update it just by opening the GitHub app and clicking "sync".

If you spot a bug in the library, you can [raise an issue](https://github.com/nanophotonics/nplab/issues) on GitHub, which helps us keep track of problems.

If you can fix a bug in the code, or if there's a new feature you want to add, do the following:

1. Ideally, log it as an issue.
2. Create a new branch (there's a button for this in the GitHub app, and don't worry - you can click it after you've made changes).
3. Click "commit" to save your modified code to this new branch.  This won't affect anyone else.
4. Click "sync" or "publish" to make your branch available to everyone.
5. Create a pull request (can also be done from the GitHub app) to ask for your changes to be pulled into the main library.

You should probably then speak to someone who's maintaining the library, who will merge the pull request.  It's best to do things this way unless the bug fix is really trivial - otherwise it's easy to break code by changing things without checking.

NB you can update your branch with changes from "master", so you don't miss out on other people's improvements.