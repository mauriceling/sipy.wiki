Overarching purpose: Operations / commands to view / change the behaviour of SiPy.

The following sets of commands are implemented:
1. [environment](https://github.com/mauriceling/sipy/wiki/Platform-Management#environment)
1. [execute](https://github.com/mauriceling/sipy/wiki/Platform-Management#execute)
1. [log](https://github.com/mauriceling/sipy/wiki/Platform-Management#log)
1. [set](https://github.com/mauriceling/sipy/wiki/Platform-Management#set)
1. [show](https://github.com/mauriceling/sipy/wiki/Platform-Management#show)
1. [systest](https://github.com/mauriceling/sipy/wiki/Platform-Management#systest)

***

### Environment
**Purpose:** Manage SiPy environment.

**Commands:**
1. ```environment combine``` to combine environment variable (for display and diagnostic purposes). Implemented since [[Release 0.7.0 (Keropok)]].
1. ```environment del-all``` to clear all command history, data, and results. Implemented since [[Release 0.7.0 (Keropok)]].
1. ```environment del-data <data name>``` to delete a data variable. Implemented since [[Release 0.7.0 (Keropok)]].
1. ```environment del-item <history number>``` to delete a command history and its associated result. Implemented since [[Release 0.7.0 (Keropok)]].
1. ```environment execlog path=<file path of saved environment> format=<format>``` to save the current session as an execution log for documentation purposes and not meant to be loaded back to workspace. Implemented since [[Release 0.9.0 (Chocolate Banana Muffin)]] for ```ini``` and ```json``` formats (default format is ```ini```).
1. ```environment load path=<file path of saved environment> format=<format>``` to load workspace (commands, data, timestamp, and history) from a file. Implemented since [[Release 0.7.0 (Keropok)]] for ```ini``` and ```json``` formats (default format is ```ini```).
1. ```environment save name=<name to save to> format=<format to save as>``` to save workspace (commands, data, timestamp, and history) into a file. Implemented since [[Release 0.7.0 (Keropok)]] for ```ini``` and ```json``` formats (default format is ```ini```).

***

### Execute
**Purpose:** Performs external script execution.

**Commands:**
1. ```execute r <script path> {keyword parameters to the script file}``` to execute an R script. For example, ```execute r example_scripts\\r_lm.R inputfile=example_scripts\\lm_data.csv formula="yN ~ x1 + x2 + x3 + x4 + x5"```. Implemented since [[Release 0.8.0 (Mango Yoghurt Cake)]].
1. ```execute julia <script path> {keyword parameters to the script file}``` to execute a Julia script. For example, ```execute julia example_scripts\\julia_lm.jl inputfile=example_scripts\\lm_data.csv response=yN predictors="x1,x2,x3,x4,x5"```. Implemented since [[Release 0.8.0 (Mango Yoghurt Cake)]].
1. ```execute python <script path> {keyword parameters to the script file}``` to execute an Python script. For example, ```execute python example_scripts\python_lm.py inputfile=example_scripts\lm_data.csv response=yN predictors="x1,x2,x3,x4,x5"```. Implemented since [[Release 0.8.0 (Mango Yoghurt Cake)]].
1. ```execute shell command=<command to execute>``` to execute a shell command. For example, ```execute shell command="dir /p | findstr "sipy*""```. Implemented since [[Release 0.8.0 (Mango Yoghurt Cake)]].
1. ```.<command to execute>``` is a syntactic shortcut to execute a shell command. For example, ```.dir /p | findstr "sipy*"```. Implemented since [[Release 0.8.0 (Mango Yoghurt Cake)]].

***

### Log
**Purpose:** Functions for processing execution log files.

**Commands:**
1. ```log compare_system name=<name of log file>``` to compare the current system to the system recorded in the log file. Implemented since [[Release 0.11.0 (Long Island Peach Tea)]].
1. ```log compare_result name=<name of log file>``` to extract the commands from the log file, re-execute, and compare the results of each command execution to that in the log file. Implemented since [[Release 0.11.0 (Long Island Peach Tea)]].
1. ```log extract_history name=<name of log file>``` to extract the commands from the log file. Implemented since [[Release 0.11.0 (Long Island Peach Tea)]].
1. ```log read name=<name of log file>``` to read the log file. Implemented since [[Release 0.11.0 (Long Island Peach Tea)]].
1. ```log save name=<name to save to> format=<format to save as>``` to save current session history into the log file. Implemented since [[Release 0.11.0 (Long Island Peach Tea)]].
***

### Set
**Purpose:** Set / change various status of SiPy.

**Commands:**
1. ```set {current_directory|cwd} <new current directory>``` to change current working directory. Implemented since [[Release 0.5.0 (Watermelon)]].
1. ```set prompt <new prompt>``` to change prompt. Implemented since [[Release 0.5.0 (Watermelon)]].
1. ```set timing {True|False}``` to time the command. Implemented since [[Release 0.9.0 (Chocolate Banana Muffin)]].
1. ```set {separator|sep} <new separator>``` to change separator / delimiter. Implemented since [[Release 0.5.0 (Watermelon)]].

***

### Show
**Purpose:** Show the status of SiPy.

**Commands:**
1. ```show {available_plugins|aplug|a}``` to show available plugins. Implemented since [[Release 0.5.0 (Watermelon)]].
1. ```show {environment|env|e}``` to show environmental variables. Implemented since [[Release 0.1.0 (Giant Turtle)]].
1. ```show {data|d}``` to show all the variables. Implemented since [[Release 0.1.0 (Giant Turtle)]].
1. ```show {data|d} [variable name]``` to show a specific variable. Implemented since [[Release 0.1.0 (Giant Turtle)]].
1. ```show {history|hist|h}``` to show the executed commands of the current session. Implemented since [[Release 0.1.0 (Giant Turtle)]].
1. ```show {item|i} <history number>``` to show a specific command in history and its corresponding results. Implemented since [[Release 0.1.0 (Giant Turtle)]].
1. ```show {modules|mod|m}``` to show the list of available modules. Implemented since [[Release 0.1.0 (Giant Turtle)]].
1. ```show {result|r}``` to show all the results from command execution. Implemented since [[Release 0.1.0 (Giant Turtle)]].
1. ```show {timestamp|ts|t}``` to show timestamps of operations. Implemented since [[Release 0.9.0 (Chocolate Banana Muffin)]].

***

### Systest
**Purpose:** Test SiPy system

**Commands:**
1. ```systest plugin_system``` to test plugin system. Implemented since [[Release 0.6.0 (Otoro-Chutoro Continuum)]].
