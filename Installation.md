Welcome and thank you for choosing SiPy. We hope that you will have a pleasant journey with us.

Before we start, you will need to install SiPy. There are 3 methods for installing Sipy:

* [Installation by Forking](#Installation-by-Forking) - Preferred method as it is more thorough but it takes more steps. You will need this if you intend to develop for SiPy; such as, writing new plugins. This will require you to install [Anaconda distribution of Python](https://www.anaconda.com/download).
* [Installation by Cloning](#Installation-by-Cloning) - Fewer steps but less thorough. This will require you to install [Anaconda distribution of Python](https://www.anaconda.com/download).
* [No Installation Method](#No-Installation-Method) - Results in much slower startup but you do not need a Python installation; hence, useful for purely end-users.

***

# <a name="Installation-by-Forking">Installation by Forking</a>

1. You will need to have a GitHub account, which can register for an account [here](https://github.com). You can learn more about Git and Git processes [here](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics).
1. Once you log in, click on discover repository and search for "SiPy" or you can go directly to my [SiPy](https://github.com/mauriceling/sipy) repository and click on **Fork** at the top right hand corner. This will fork SiPy from my repository to yours. This will recreate a _linked_ replica of SiPy from my repository (https://github.com/mauriceling/sipy) to yours (https://github.com/[your-GitHub-user-name]/sipy). This linking is important for updating purposes, and it is this linking that requires more steps.
1. You will need to download and install a Git client - there are many choices in this area. I recommend [Github Desktop](https://desktop.github.com/) as a graphical-based Git client.
1. Then you need to clone SiPy from your GitHub repository on the cloud / internet (https://github.com/XXXXX/sipy where XXXXX is your GitHub user name) into your local machine (usually, your laptop). If you are done with this step, the SiPy will be linked to the SiPy in your GitHub repository; which, in turn, is linked to SiPy in my repository (https://github.com/mauriceling/sipy) - _This link is critical._
1. Next, you will need to install [Anaconda distribution of Python](https://www.anaconda.com/download).

To test your installation:
1. Launch command line
1. Go to AdvanceSyn Toolkit folder within command line
1. Execute `python astools.py systemdata`. If you get an error suggesting that `fire` is not found, it is likely that you have 2 versions of Python in your computer (usually the case if you are using Mac OSX or other Linux-based systems); then, you will probably need to execute `python3 astools.py systemdata` instead.
1. Finally, install all the external tools and dependencies needed by AdvanceSyn Toolkit by executing `python astools.py installdep` or `python3 astools.py systemdata`, depending on the response of the last instruction.

If you don't see any errors, **CONGRATULATIONS and lets have a drink**.
***

# <a name="Installation-by-Cloning">Installation by Cloning</a>

1. You can download AdvanceSyn Toolkit from [here](https://github.com/mauriceling/advancesyntoolkit/archive/master.zip) and unzip it. It will produce a folder called _advancesyntoolkit-master_, which you can rename into _advancesyntoolkit_ if you like.
1. Next, you will need to install Python programming platform on your computer / laptop. You will need Python 3.7 (You may use Python 3.8 if you do not need to use Cameo), which can be downloaded [here](https://www.python.org/downloads/). If you are using **Windows**, please remember to [set the path](https://www.tutorialspoint.com/python/python_environment.htm).

To test your installation:
1. Launch command line
1. Go to AdvanceSyn Toolkit folder within command line
1. Execute `python astools.py systemdata`. If you get an error suggesting that `fire` is not found, it is likely that you have 2 versions of Python in your computer (usually the case if you are using Mac OSX or other Linux-based systems); then, you will probably need to execute `python3 astools.py systemdata` instead.
1. Finally, install all the external tools and dependencies needed by AdvanceSyn Toolkit by executing `python astools.py installdep` or `python3 astools.py systemdata`, depending on the response of the last instruction.

If you don't see any errors, **CONGRATULATIONS and lets have a drink**.