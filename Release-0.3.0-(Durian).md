Release 0.3.0 (Durian), on 28 January 2023.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.3.0.zip)
* [Windows GUI application](https://github.com/mauriceling/sipy/releases/download/v0.3.0/sipy.exe) (Single executable file)
* [Windows command line application](https://github.com/mauriceling/sipy/releases/download/v0.3.0/sipy_CLI.exe) (Single executable file)
* [Windows application](https://github.com/mauriceling/sipy/releases/download/v0.3.0/sipy.zip) (Zipped folder containing GUI and command line executable files)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.3.0)

### Data Analysis
* 1-sample t-test on data frame (wide format): ```ttest 1s {dataframe|df|frame|table} wide <variable name> <series name> <population mean>``` 
* 1-way ANOVA on data frame (wide format): ```anova 1way {dataframe|df|frame|table} <variable name>```
* 2-samples t-test assuming equal variance on data frame (wide format): ```ttest 2se {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* 2-samples t-test assuming unequal variance on data frame (wide format): ```ttest 2su {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* Bartlett's test on data frame (wide format): ```variance bartlett {dataframe|df|frame|table} wide <variable name>```
* Fligner-Killeen's test on data frame (wide format): ```variance fligner {dataframe|df|frame|table} wide <variable name>```
* Levene's test on data frame (wide format): ```variance levene {dataframe|df|frame|table} wide <variable name>```
* Normality test using kurtosis on data frame (wide format)
* Normality test using skew on data frame (wide format)
* Paired t-test assuming equal variance on data frame (wide format): ```ttest paired {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* Standard error on data frame (wide format)

### Data Management
* Extracting a column from data frame into a new variable: ```let <new_variable_name> from {dataframe|df|frame|table} <existing_variable_name> <series name>```

**Tidbits:** 
1. The code name "Durian" was given by my colleague, Mr. Loh Han Liat. On January 25, 2023; I walked over to his cubicle and asked "Han Liat, what is your favourite food?" With his absolutely confused and tired look, he blurted "durian".
1. January 28, 2023 is also this year's [Renri (人日)](https://en.wikipedia.org/wiki/Renri) in Chinese calendar.