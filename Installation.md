Welcome and thank you for choosing SiPy. We hope that you will have a pleasant journey with us.

Before we start, you will need to install SiPy. There are 2 methods for installing Sipy:

* [Installation by Forking](#Installation-by-Forking) - Preferred method as it is more thorough but it takes more steps. You will need this if you intend to develop for SiPy; such as, writing new plugins. This will require you to install [Anaconda distribution of Python](https://www.anaconda.com/download).
* [No Installation Method 1 (Deprecated)](#No-Installation-Method-1) - Results in much slower startup but you do not need a Python installation; hence, useful for purely end-users. **The last version for this method is [Release 0.5.0 (Watermelon)](https://github.com/mauriceling/sipy/wiki/Release-0.5.0-%28Watermelon%29).**
* [No Installation Method 2 (Portable SiPy)](#No-Installation-Method-2) - A portable version of Python for Windows is included; hence, you do not need a Python installation if you are using Windows. Therefore, this is useful for purely end-users on Windows platform. **This method is only available from [Release 0.10.0 (Mulberry Honey Gose)](https://github.com/mauriceling/sipy/wiki/Release-0.10.0-%28Mulberry-Honey-Gose%29).**

***

# <a name="Installation-by-Forking">Installation by Forking</a>

1. Setup Github Account, Github Desktop, Anaconda Distribution of Python
    1. You will need to have a GitHub account, which can register for an account [here](https://github.com). You can learn more about Git and Git processes [here](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics).
    1. You will need to download and install a Git client - there are many choices in this area. I recommend [Github Desktop](https://desktop.github.com/) as a graphical-based Git client.
    1. Next, you will need to install [Anaconda distribution of Python](https://www.anaconda.com/download).

1. Fork and Clone SiPy
    1. Log into your Github account at https://github.com
    1. Once you log in, click on discover repository and search for "SiPy" or you can go directly to my [SiPy](https://github.com/mauriceling/sipy) repository and click on **Fork** at the top right hand corner. This will fork SiPy from my repository to yours. This will recreate a _linked_ replica of SiPy from my repository (https://github.com/mauriceling/sipy) to yours (https://github.com/[your-GitHub-user-name]/sipy). This linking is important for updating purposes, and it is this linking that requires more steps.
    1. Then you need to clone SiPy from your GitHub repository on the cloud / internet (https://github.com/XXXXX/sipy where XXXXX is your GitHub user name) into your local machine (usually, your laptop). If you are done with this step, the SiPy will be linked to the SiPy in your GitHub repository; which, in turn, is linked to SiPy in my repository (https://github.com/mauriceling/sipy) - _This link is critical._

1. Setup Python Virtual Environment for SiPy
    1. Launch Anaconda Prompt from Start. By default, this will enable a Python Virtual Environment called "base".
    1. Go to SiPy folder within command line.
    1. Execute `python installation.py build sipy`. This will setup a Python Virtual Environment called "sipy", using [Conda](https://conda.io/projects/conda/en/latest/user-guide/). Hence, you now have 2 Python Virtual Environments - "base" and "sipy".

1. Launch SiPy
    1. Launch Anaconda Prompt from Start. By default, this will enable a Python Virtual Environment called "base".
    1. Activate "sipy" virtual environment by executing `conda activate sipy`.
    1. Go to SiPy folder within command line.
    1. Launch SiPy command line version by executing `python sipy.py`, or SiPy basic GUI version by executing `python sipy.py bgui`.

If you don't see any errors, **CONGRATULATIONS and lets have a drink**.

***

# <a name="No-Installation-Method-1">No Installation Method #1 (Deprecated)</a>

**The last version for this method is [Release 0.5.0 (Watermelon)](https://github.com/mauriceling/sipy/wiki/Release-0.5.0-%28Watermelon%29).**

1. Go to SiPy release page - https://github.com/mauriceling/sipy/releases
1. Find the latest release (assuming that the latest release is v0.5.0), click on the corresponding "Assets".
1. Download 
    1. `sipy.exe` if you just want the Windows GUI application,
    1. `sipy_CLI.exe` if you just want the Windows command line application, or
    1. `sipy.zip` if you want both Windows GUI and command line applications.
1. Unzip `sipy.zip` into a new folder if you have downloaded it.
1. Double-click on `sipy_CLI.exe` or `sipy.exe` to launch SiPy command line version or SiPy GUI version, respectively.

***

# <a name="No-Installation-Method-2">No Installation Method #2 (Portable SiPy)</a>

**This method is only available from [Release 0.10.0 (Mulberry Honey Gose)](https://github.com/mauriceling/sipy/wiki/Release-0.10.0-%28Mulberry-Honey-Gose%29) and only for Windows users.**

1. Go to SiPy release page - https://github.com/mauriceling/sipy/releases
1. Find the latest release (assuming that the latest release is v0.10.0), click on the corresponding "Assets".
1. Download the corresponding `Portable-SiPy-<version>.zip`; for example, `Portable-SiPy-0.10.0.zip`.
1. Unzip into a new folder.
1. Double-click on `sipy-CLI.bat` or `sipy_jupyter.bat` to launch SiPy command line version or SiPy in JupyterLab / Jupyter Notebook, respectively.