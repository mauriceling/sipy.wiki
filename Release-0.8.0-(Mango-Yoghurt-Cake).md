Release 0.8.0 (Mango Yoghurt Cake), dated 09 January 2026.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.8.0.zip)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.8.0)

If you are on Mac OSX or Linux, you will need to have [R](https://www.r-project.org/) and [Julia](https://julialang.org/) installed separately, and able to launch them via Terminal.

### Data Management
1. ```let <variable_name> csv <file name>```

### Platform Management
1. ```execute r <script path> {keyword parameters to the script file}``` to execute an R script. For example, ```execute r example_scripts\\r_lm.R inputfile=example_scripts\\lm_data.csv formula="yN ~ x1 + x2 + x3 + x4 + x5"```. 
1. ```execute julia <script path> {keyword parameters to the script file}``` to execute a Julia script. For example, ```execute julia example_scripts\\julia_lm.jl inputfile=example_scripts\\lm_data.csv response=yN predictors="x1,x2,x3,x4,x5"```.
1. ```execute python <script path> {keyword parameters to the script file}``` to execute an Python script. For example, ```execute python example_scripts\python_lm.py inputfile=example_scripts\lm_data.csv response=yN predictors="x1,x2,x3,x4,x5"```. 
1. ```execute shell command=<command to execute>``` to execute a shell command. For example, ```execute shell command="dir /p | findstr "sipy*""```. 
1. ```.<command to execute>``` is a syntactic shortcut to execute a shell command. For example, ```.dir /p | findstr "sipy*"```. 

**Tidbits:** This code name, Mango Yoghurt Cake, was given by Nicholas Liew as one of the weird cakes that he had eaten.