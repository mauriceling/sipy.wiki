Release 0.4.0 (Bubble Tea), dated 10 June 2023.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v.0.4.0.zip)
* [Windows GUI application](https://github.com/mauriceling/sipy/releases/download/v.0.4.0/sipy.exe) (Single executable file)
* [Windows command line application](https://github.com/mauriceling/sipy/releases/download/v.0.4.0/sipy_CLI.exe) (Single executable file)
* [Windows application](https://github.com/mauriceling/sipy/releases/download/v.0.4.0/sipy.zip) (Zipped folder containing GUI and command line executable files)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v.0.4.0)

### Data Analysis
* Biweight midcorrelation: ```correlate bicor {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate bicor {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Calculate effect size using area under the curve: ```compute_effsize auc {list|series|tuple|vector} <variable name> <population mean>``` and  ```compute_effsize auc {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Calculate effect size using common language effect size: ```compute_effsize cles {list|series|tuple|vector} <variable name> <population mean>``` and  ```compute_effsize cles {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Calculate effect size using Cohen D: ```compute_effsize cohen {list|series|tuple|vector} <variable name> <population mean>``` and  ```compute_effsize cohen {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Calculate effect size using eta-square: ```compute_effsize eta-square {list|series|tuple|vector} <variable name> <population mean>``` and  ```compute_effsize eta-square {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Calculate effect size using Hedges g: ```compute_effsize hedges {list|series|tuple|vector} <variable name> <population mean>``` and  ```compute_effsize hedges {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Calculate effect size using none: ```compute_effsize none {list|series|tuple|vector} <variable name> <population mean>``` and  ```compute_effsize none {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Calculate effect size using odds ratio: ```compute_effsize odds-ratio {list|series|tuple|vector} <variable name> <population mean>``` and  ```compute_effsize odds-ratio {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Calculate effect size using Pearson correlation coefficient: ```compute_effsize r {list|series|tuple|vector} <variable name> <population mean>``` and  ```compute_effsize r {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Distance Correlation: ```correlate distance {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate distance {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Kendall tau-B correlation: ```correlate kendall {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate kendall {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Mann-Whitney U-test: ```ttest mwu {list|series|tuple|vector} <variable name A> <variable name B>``` and ```ttest mwu {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* One-way repeated measures ANOVA on wide dataframe: ```anova rm {dataframe|df|frame|table} wide <variable name>```
* Pearson product-moment correlation: ```correlate pearson {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate pearson {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Percent bend correlation: ```correlate percbend {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate percbend {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Skipped correlation: ```correlate skipped {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate skipped {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Spearman rank-order correlation: ```correlate spearman {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate spearman {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Wilcoxon Signed-Rank test: ```ttest wilcoxon {list|series|tuple|vector} <variable name A> <variable name B>``` and ```ttest wilcoxon {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```


**Tidbits:** The code name "Bubble Tea" was given by [Mathialagan Mugundhan](https://github.com/Mugu17777777).