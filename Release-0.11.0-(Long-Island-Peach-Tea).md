Release 0.11.0 (Long Island Peach Tea), dated 20 September 2026.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.11.0.zip)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.11.0)
* [Portable-SiPy-0.11.0.zip](https://github.com/mauriceling/sipy/releases/download/v0.11.0/Portable-SiPy-0.11.0.zip) for Windows

If you are on Mac OSX or Linux, you will need to have [R](https://www.r-project.org/) and [Julia](https://julialang.org/) installed separately, and able to launch them via Terminal.

### Platform Management
1. ```log compare_system name=<name of log file>``` to compare the current system to the system recorded in the log file.
1. ```log compare_result name=<name of log file>``` to extract the commands from the log file, re-execute, and compare the results of each command execution to that in the log file.
1. ```log extract_history name=<name of log file>``` to extract the commands from the log file.
1. ```log read name=<name of log file>``` to read the log file.
1. ```log save name=<name to save to> format=<format to save as>``` to save current session history into the log file.