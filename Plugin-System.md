A SiPy plugin (also known as add-ons) is a fundamentally modular and reusable component that extends the functionality of SiPy, and is also dynamically loaded and executed when needed. SiPy plugin system is only functionally tested in [[Release 0.6.0 (Otoro-Chutoro Continuum)]] using [pingouin](https://github.com/mauriceling/sipy/blob/main/sipy_plugins/pingouin.py) as a trial. All plugins should reside in ```sipy_plugins``` folder.

There are 3 user commands for plugins
1. ```pg <plugin name> purpose``` which calls the ```<plugin>.purpose()``` function to display a short description of the plugin
1. ```pg <plugin name> usage``` which calls the ```<plugin>.usage()``` function to display the way to use the plugin. This can be considered as the manual page for the plugin.
1. ```pg <plugin name> [keyword argument for the specific plugin]``` which executes the operations of the specific plugin based on the required keyword argument(s).

The simplest way to start is by using ```pg pingouin usage``` to see the functions in [pingouin](https://github.com/mauriceling/sipy/blob/main/sipy_plugins/pingouin.py) plugin and start playing with it.




