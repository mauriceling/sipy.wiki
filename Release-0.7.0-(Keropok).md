Release 0.7.0 (Keropok), dated 05 December 2025.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.7.1.zip)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.7.1)

If you are on Mac OSX or Linux, you will need to have [R](https://www.r-project.org/) installed separately, and able to launch R via Terminal.

**Reference:** Ambel, W, Ling, MHT. 2026. [SiPy 0.7.0 – R-Based ANOVA and Survival Analyses](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-0.7.0-%E2%80%93-R-Based-ANOVA-and-Survival-Analyses). Open Access Journal of Science 9: 1-5.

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

**R-based Survival Analysis:**
1. ```rsurvival aft data=<dataframe> time=<time> event=<event> covariates=<cov1,cov2,...>```
1. ```rsurvival {competing|competing-risks} data=<dataframe> time=<time> event=<event> cause=<cause> [covariates=<...>] [group=<group>]```
1. ```rsurvival {cox|coxph} data=<dataframe> time=<time> event=<event> covariates=<cov1,cov2,...>```
1. ```rsurvival {coxint|cox-interaction} data=<dataframe> time=<time> event=<event> covariates=<cov1,cov2,...>```
1. ```rsurvival {expaft|exponential-aft} data=<dataframe> time=<time> event=<event> covariates=<cov1,cov2,...>```
1. ```rsurvival {frailtycox|frailty-cox} data=<dataframe> time=<time> event=<event> group=<frailty_group> covariates=<cov1,cov2,...>```
1. ```rsurvival {intcens|interval-censored} data=<dataframe> time1=<time1> time2=<time2> event=<event> [group=<group>]```
1. ```rsurvival {intnp|interval-np} data=<dataframe> time1=<time1> time2=<time2> event=<event> group=<group>```
1. ```rsurvival {intpar|interval-par} data=<dataframe> time1=<time1> time2=<time2> event=<event> covariates=<...> [dist=<weibull>]```
1. ```rsurvival {intsp|interval-sp} data=<dataframe> time1=<time1> time2=<time2> event=<event> covariates=<...>```
1. ```rsurvival {int-aft|interval-aft} data=<dataframe> time1=<time1> time2=<time2> event=<event> covariates=<...>```
1. ```rsurvival {km|kaplan|kaplan-meier} data=<dataframe> time=<time> event=<event> group=<group>```
1. ```rsurvival {ltcox|left-truncated-cox} data=<dataframe> entry=<entry> time=<time> event=<event> covariates=<cov1,cov2,...>```
1. ```rsurvival {logrank|log-rank} data=<dataframe> time=<time> event=<event> group=<group>```
1. ```rsurvival {tdcox|time-dependent-cox} data=<dataframe> time=<time> event=<event> covariates=<timevarying,...>```

### Platform Management
1. ```environment combine```
1. ```environment del-all```
1. ```environment del-data <data name>```
1. ```environment del-item <history number>``` 
1. ```environment load path=<file path of saved environment> format=<format>```
1. ```environment save name=<name to save to> format=<format to save as>```

**Tidbits:** This code name, Keropok, was given by Alex Tang.