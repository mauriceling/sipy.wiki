Release 0.5.0 (Watermelon), dated 17th November 2023.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.5.0.zip)
* [Windows GUI application](https://github.com/mauriceling/sipy/releases/download/v0.5.0/sipy.exe) (Single executable file)
* [Windows command line application](https://github.com/mauriceling/sipy/releases/download/v0.5.0/sipy_CLI.exe) (Single executable file)
* [Windows application](https://github.com/mauriceling/sipy/releases/download/v0.5.0/sipy.zip) (Zipped folder containing GUI and command line executable files)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.5.0)

### Data Management
1. ```let <new_variable_name> melt <existing_variable_name> factor_name=<name of new factor> value_name=<name of value>```

### Data Analysis
**Keyword arguments for regression (regress):**
* ```regress linear y=<dependent variable name> x=<independent variable name>```
* ```regress linear y=<dependent variable name> x=<independent variable name> intercept=<intercept flag>```
* ```regress logistic y=<dependent variable name> x=<independent variable name>```

**Keyword arguments for t-tests (ttest):**
* ```ttest 1s {list|series|tuple|vector} data=<variable name> mu=<population mean>```
* ```ttest 1s {dataframe|df|frame|table} wide data=<variable name>.<series name> mu=<population mean>```
* ```ttest 2se {list|series|tuple|vector} data=<variable name A>;<variable name B>```
* ```ttest 2se {dataframe|df|frame|table} wide data=<variable name>.<series name A>;<variable name>.<series name B>```
* ```ttest 2su {list|series|tuple|vector} data=<variable name A>;<variable name B>```
* ```ttest 2su {dataframe|df|frame|table} wide data=<variable name>.<series name A>;<variable name>.<series name B>```
* ```ttest mwu {list|series|tuple|vector} data=<variable name A>;<variable name B>```
* ```ttest mwu {dataframe|df|frame|table} wide data=<variable name>.<series name A>;<variable name>.<series name B>```
* ```ttest paired {list|series|tuple|vector} data=<variable name A>;<variable name B>```
* ```ttest paired {dataframe|df|frame|table} wide data=<variable name>.<series name A>;<variable name>.<series name B>```
* ```ttest tost {list|series|tuple|vector} data=<variable name A>;<variable name B>```
* ```ttest tost {dataframe|df|frame|table} wide data=<variable name>.<series name A>;<variable name>.<series name B>```
* ```ttest wilcoxon {list|series|tuple|vector} data=<variable name A>;<variable name B>```
* ```ttest wilcoxon {dataframe|df|frame|table} wide data=<variable name>.<series name A>;<variable name>.<series name B>```

**Keyword arguments for variance tests (variance):**
* ```variance bartlett {list|series|tuple|vector} data=<variable name 1>;<variable name 2>; ... ;<variable name N>```
* ```variance bartlett {dataframe|df|frame|table} wide data=<variable name>```
* ```variance fligner {list|series|tuple|vector} data=<variable name 1>;<variable name 2>; ... ;<variable name N>```
* ```variance fligner {dataframe|df|frame|table} wide data=<variable name>```
* ```variance levene {list|series|tuple|vector} data=<variable name 1>;<variable name 2>; ... ;<variable name N>```
* ```variance levene {dataframe|df|frame|table} wide data=<variable name>```

### Platform Management
1. ```set {current_directory|cwd} <new current directory>```
1. ```set prompt <new prompt>``` to change prompt.
1. ```set {separator|sep} <new separator>``` to change separator / delimiter.
1. ```show {available_plugins|aplug|a}```

**Tidbits:** The code name "Watermelon" was given by [Marcus Chua](https://MarcusChuaTongEn.github.io).
