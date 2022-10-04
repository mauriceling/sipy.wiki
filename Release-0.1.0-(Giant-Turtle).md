Inaugural release, Release 0.1.0 (Giant Turtle), on 01 October 2022.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.1.0.zip)
* [Windows command line application](https://github.com/mauriceling/sipy/releases/download/v0.1.0/sipy.exe)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.1.0)

### Data Management
1. ```let <variable name> be {dataframe|df|frame|table} <data descriptor>```
1. ```let <variable_name> be {list|series|tuple|vector} <comma-separated values>```
1. ```let <variable_name> be {numeric|number|num|integer|int|float|value} <value>```
1. ```read excel <variable_name> from <file_name> <sheet_name>```

### Data Analysis
1. ```anova 1way {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```
1. ```describe {kurtosis|kurt} <variable_name>```
1. ```describe {skew|sk} <variable_name>```
1. ```describe {stdev|stdev.s|s|sd} <variable_name>```
1. ```describe se <variable_name>```
1. ```describe {var|var.s} <variable_name>```
1. ```mean {arithmetic|amean|average|avg|mean} <variable_name>```
1. ```mean {geometric|gmean|geo} <variable_name>```
1. ```mean {harmonic|hmean|harm} <variable_name>```
1. ```normality kurtosis <variable_name>```
1. ```normality {jarquebera|jb} <variable_name>```
1. ```normality {shapirowilk|sw} <variable_name>```
1. ```normality {skewtest|sk} <variable_name>```
1. ```regress linear <dependent variable name> <independent variable name> [False for intercept=0]```
1. ```regress logistic <dependent variable name> <independent variable name>```
1. ```ttest 1s {list|series|tuple|vector} <variable name> <population mean>```
1. ```ttest 2se {list|series|tuple|vector} <variable name A> <variable name B>```
1. ```ttest 2su {list|series|tuple|vector} <variable name A> <variable name B>```
1. ```ttest paired {list|series|tuple|vector} <variable name A> <variable name B>```
1. ```variance bartlett {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```
1. ```variance fligner {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```
1. ```variance levene {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```

### Platform Management
1. ```show {environment|env|e}```
1. ```show {data|d} [variable name]```
1. ```show {history|hist|h}```
1. ```show {item|i} <history number>```
1. ```show {modules|mod|m}```
1. ```show {result|r}```