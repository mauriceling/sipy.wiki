Release 0.7.0 (Keropok), dated xxx.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.7.0.zip)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.7.0)

If you are on Mac OSX or Linux, you will need to have [R](https://www.r-project.org/) installed separately, and able to launch R via Terminal.

### Data Management
1. ```let <new_variable_name> merge <existing_variable_name A> <existing_variable_name B> on=<column to merge on> how=<type of merge>```
1. ```let <new_variable_name> pivot <existing_variable_name> columns=<column to pivot> values=<values column>```
1. ```read csv <variable_name> from <file_name>```
1. ```read csv <variable_name> from <URL>```

### Data Analysis
**R-based ANOVA:**
1. ```ranova ancova data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> covariates=<covariate 1>,<covariate 2>, ..., <covariate 3> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```
1. ```ranova anova data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```
1. ```ranova friedman data=<dataframe> y=<dependent variable> x=<independent variable> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```
1. ```ranova kruskal data=<dataframe> y=<dependent variable> x=<independent variable> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```
1. ```ranova mancova data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> covariates=<covariate 1>,<covariate 2>, ..., <covariate 3> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```
1. ```ranova manova data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```
1. ```ranova permutation data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```
1. ```ranova welch data=<dataframe> y=<dependent variable> x=<independent variable> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

### Platform Management
1. ```environment combine```
1. ```environment del-all```
1. ```environment del-data <data name>```
1. ```environment del-item <history number>``` 
1. ```environment load path=<file path of saved environment> format=<format>```
1. ```environment save name=<name to save to> format=<format to save as>```

**Tidbits:** This code name, Keropok, was given by Alex Tang.