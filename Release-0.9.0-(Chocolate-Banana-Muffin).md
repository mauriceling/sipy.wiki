Release 0.9.0 (Chocolate Banana Muffin), dated 01 April 2026.

* [Source code (zip)](https://github.com/mauriceling/sipy/archive/refs/tags/v0.9.0.zip)
* [Release Page](https://github.com/mauriceling/sipy/releases/tag/v0.9.0)

If you are on Mac OSX or Linux, you will need to have [R](https://www.r-project.org/) and [Julia](https://julialang.org/) installed separately, and able to launch them via Terminal.

The most important part of Release 0.9.0 (Chocolate Banana Muffin) is the implementation and release of [[SiPy Kernel for Jupyter Notebook / JupyterLab]].

**Reference:** Ambel, W, Ling, MHT. 2026. [SiPy Kernel for Jupyter](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-Kernel-for-Jupyter). Medical - Clinical - Research 2(3):59-65.

### Data Analysis
* ```plot boxplot {dataframe|df|frame|table} <variable name> x=<column name> y=<column name>```
* ```plot boxplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name>```
* ```plot boxplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name> hue=<column name> palette=<palette name> ...```
* ```plot heatmap {dataframe|df|frame|table} <variable name> x=<column name> y=<column name>```
* ```plot heatmap {dataframe|df|frame|table} data=<variable name>```
* ```plot heatmap {dataframe|df|frame|table} data=<variable name> ...```
* ```plot histplot {list|series|tuple|vector} <variable name>```
* ```plot histplot {list|series|tuple|vector} data=<variable name>```
* ```plot histplot {list|series|tuple|vector} data=<variable name> bins=<int> kde=<bool> ...```
* ```plot histplot {dataframe|df|frame|table} data=<variable name>.<column name> bins=<int> kde=<bool> ...```
* ```plot regplot {dataframe|df|frame|table} <variable name> x=<column name> y=<column name>```
* ```plot regplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name>```
* ```plot regplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name> order=<int> scatter=<bool> color=<color> ...```
* ```plot scatterplot {dataframe|df|frame|table} <variable name> x=<column name> y=<column name>```
* ```plot scatterplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name>```
* ```plot scatterplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name> hue=<column name> size=<column name> palette=<palette name> ...```

### Data Analysis
* ```environment execlog path=<file path of saved environment> format=<format>```
* ```set timing {True|False}```
* ```show {timestamp|ts|t}```