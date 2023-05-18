Release 0.4.0 (Bubble Tea), scheduled.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.4.0.zip)
* [Windows GUI application](https://github.com/mauriceling/sipy/releases/download/v0.4.0/sipy.exe) (Single executable file)
* [Windows command line application](https://github.com/mauriceling/sipy/releases/download/v0.4.0/sipy_CLI.exe) (Single executable file)
* [Windows application](https://github.com/mauriceling/sipy/releases/download/v0.4.0/sipy.zip) (Zipped folder containing GUI and command line executable files)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.4.0)

### Data Analysis
* Biweight midcorrelation: ```correlate bicor {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate bicor {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Distance Correlation: ```correlate distance {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate distance {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Kendall tau-B correlation: ```correlate kendall {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate kendall {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Mann-Whitney U-test: ```ttest mwu {list|series|tuple|vector} <variable name A> <variable name B>``` and ```ttest mwu {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* Pearson product-moment correlation: ```correlate pearson {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate pearson {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Percent bend correlation: ```correlate percbend {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate percbend {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Skipped correlation: ```correlate skipped {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate skipped {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Spearman rank-order correlation: ```correlate spearman {list|series|tuple|vector} <variable name> <population mean>``` and ```correlate spearman {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* Wilcoxon Signed-Rank test: ```ttest wilcoxon {list|series|tuple|vector} <variable name A> <variable name B>``` and ```ttest wilcoxon {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```