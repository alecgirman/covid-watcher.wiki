# Requirements

In order to setup COVID-19 Watcher on your system, you need the following software installed:

* [Git](https://git-scm.com/)

* [Python 3](https://www.python.org/)

* The [`requests`](https://requests.readthedocs.io/en/master/) package for Python 3

## Windows

In order to run this software, you must be running Windows 7 or later (Windows 7, 8, 10, etc).  Windows does not come with Git or Python, so if you are unsure about having them installed, then you probably don't.  You can download Git and Python from the links above, and don't worry about `requests`.  Both Git and Python have a simple installer that is straight forward and requires little explanation.  However, if asked to 'add to Windows environment variables/ the PATH environment variable', make sure to check the box.  The next step will not work if Python is not in your PATH, and you will not be able to use Git if it is not setup with your PATH correctly.

After installing Python and Git, open up a command line window.  This can be done by holding the Windows button and pressing the R key.  Then type `cmd` and press enter.  Now enter `pip install requests` and hit enter.  Answer yes to any following prompts.

## Mac OSX

Mac OSX **does** come with Python, however, it does not come with Git installed.  Use the link above and follow the installer to install Git.  Unlike Windows, you do not need to worry about any PATH or environment variables.
For future reference, in order to open a command line window in Mac OSX, open your lists of applications and find `Terminal`.

## Linux

You already have everything installed!  It is also assumed you know how to open a terminal.

## Installing the software

Open a command line/terminal window once youre in the folder you want to be (If you're unsure, just open it on your desktop or the home folder by default).  Now enter `git clone https://github.com/alecgirman/covid-watcher`.  That process will take just a few seconds.  If you don't want git to make a new folder, use this instead: `git clone https://github.com/alecgirman/covid-watcher .`  After this, enter the folder that contains the files that you just cloned.  

**The main file of interest is `covid.py` and all of the output data files will be in the `covid/` folder.**

## Running the software

With a terminal window open in the folder with the files that you cloned, you are ready to launch the software.  There are two ways to run it: to have it run indefinitely (ideal for long term data collection) or to run it once (to collect the current data).  To run it indefinitely, use `python3 covid.py`.  To run it just once, use `python3 covid.py --once`.
