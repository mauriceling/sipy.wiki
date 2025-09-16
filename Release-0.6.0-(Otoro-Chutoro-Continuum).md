Release 0.6.0 (Otoro-Chutoro Continuum), dated 03 May 2025.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.6.0.zip)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.6.0)

**Reference for Release 0.6.0 (Otoro-Chutoro Continuum):** Tan, NTF, Mugundhan, M, Liu, T, Tan, RYH, Tang, AY, Sim, BJH, Tan, JZH, Ling, MHT. 2025. [SiPy – Bringing Python and R to the End-User in a Plugin-Extensible System](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-%E2%80%93-Bringing-Python-and-R-to-the-End-User-in-a-Plugin-Extensible-System). Medicon Medical Sciences 8(6): 32-41.

### Data Management
1. ```let <variable_name> be clist <comma-separated values>```
1. ```let <variable_name> be dlist <comma-separated values>```
1. ```let <variable_name> be slist <comma-separated values>```
1. ```systest plugin_system```

### Plugin Sysstem
1. ```pg <plugin name> [keyword argument for the specific plugin]```
1. ```pg <plugin name> purpose```
1. ```pg <plugin name> usage```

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
* ```correlate bicor {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate bicor {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```correlate distance {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate distance {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```correlate kendall {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate kendall {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```correlate pearson {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate pearson {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```correlate percbend {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate percbend {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```correlate skipped {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate skipped {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```
* ```correlate spearman {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate spearman {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Keyword arguments for descriptive statistics (describe):**
* ```describe {kurtosis|kurt} data=<variable_name>```
* ```describe {skew|sk} data=<variable_name>```
* ```describe {stdev|stdev.s|s|sd} data=<variable_name>```
* ```describe se data=<variable_name>```
* ```describe {var|var.s} data=<variable_name>```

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
* ```rregress {cloglog|cll} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {decision_tree|dt} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {elasticnet|elastic|enet} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress gamma data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {gradient_boosting|gb} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress hurdle data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {inversegaussian|igaussian} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress lasso data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {lm|linear|lin} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress multinom data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {negbinom|negbi|nb data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress poisson data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress polr data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress probit data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {quasibinom|qbinom|qb} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {quasipoisson|qpoisson|qp} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress {randomforest|rf} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress svm data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress svr data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress tweedie data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```
* ```rregress zeroinfl data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Tidbits:** Lyn, one of my primary school friends, loves Otoro and Chutoro. 