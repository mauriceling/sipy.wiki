Release 0.6.0 (Otoro-Chutoro Continuum), dated xxxxx.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.6.0.zip)
* [Windows GUI application](https://github.com/mauriceling/sipy/releases/download/v0.6.0/sipy.exe) (Single executable file)
* [Windows command line application](https://github.com/mauriceling/sipy/releases/download/v0.6.0/sipy_CLI.exe) (Single executable file)
* [Windows application](https://github.com/mauriceling/sipy/releases/download/v0.6.0/sipy.zip) (Zipped folder containing GUI and command line executable files)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.6.0)

### Data Management
1. ```let <variable_name> be clist <comma-separated values>```
1. ```let <variable_name> be dlist <comma-separated values>```
1. ```let <variable_name> be slist <comma-separated values>```
1. ```systest plugin_system```

### Data Analysis
**Keyword arguments for ANOVA (anova):**
* ```anova 1way {list|series|tuple|vector} data=<variable name 1>,<variable name 2>, ... ,<variable name N>```
* ```anova 1way {dataframe|df|frame|table} wide data=<variable name>```
* ```anova rm {dataframe|df|frame|table} wide data=<variable name>```

**Keyword arguments for effect size computation (compute_effsize):**
* ```compute_effsize none {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize none {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```compute_effsize AUC {list|series|tuple|vector} data=<variable name A>,<variable name B>``` 
* ```compute_effsize AUC {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```compute_effsize CLES {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize CLES {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```compute_effsize cohen {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize cohen {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```compute_effsize eta-square {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize eta-square {dataframe|df|frame|table} data=wide <variable name>.<series name A>,<variable name>.<series name B>```
* ```compute_effsize hedges {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize hedges {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```compute_effsize odds-ratio {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize odds-ratio {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```compute_effsize r {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize r {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Keyword arguments for correlation (correlate):**

**Keyword arguments for descriptive statistics (describe):**

**Keyword arguments for mean (mean):**
* ```mean {arithmetic|amean|average|avg|mean} data=<variable_name>```
* ```mean {geometric|gmean|geo} data=<variable_name>```
* ```mean {harmonic|hmean|harm} data=<variable_name>```

**Keyword arguments for normality tests (normality):**
* ```normality kurtosis data=<variable_name>```
* ```normality {jarquebera|jb} data=<variable_name>```
* ```normality {shapirowilk|sw} data=<variable_name>```
* ```normality {skewtest|sk} data=<variable_name>```

**R-based regression:**
* ```rregress {decision_tree|dt} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {elasticnet|elastic|enet} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {gradient_boosting|gb} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress hurdle data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress lasso data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {lm|linear|lin} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {negbinom|negbi|nb data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress poisson data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress probit data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {randomforest|rf} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress svm data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress svr data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress zeroinfl data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Tidbits:** Lyn, one of my primary school friends, loves Otoro and Chutoro. 