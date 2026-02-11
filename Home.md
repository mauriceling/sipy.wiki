# Statistics in Python (SiPy): Python-Based Statistical Graphical User Interface for Python

1. [[Genesis and History]]
1. [[Installation]]
1. [[How to Run SiPy]]
1. List of Commands
   1. [[Data Management]]: Importing and exporting data from external files
   1. Data Analysis: Analyzing the data using statistical and machine learning means
      1. [anova](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA) (Tests to compare means of 2 or more sets of observations)
      1. [category](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Category) (Tests for categorical data)
      1. [compute_effsize](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize) (Compute the effect size between 2 sets of observations)
      1. [correlate](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate) (Correlate between 2 sets of observations)
      1. [describe](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Describe) (Describe the data)
      1. [mean](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Mean) (Calculate means of data)
      1. [normality](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Normality-Test) (Tests for normality)
      1. [plot](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Plotting) (Functions for plotting graphs)
      1. [regress](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression) (Relationship between dependent and independent variables)
      1. [survival](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival) (Functions for survival analysis)
      1. [ttest](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest) (Tests to compare means of 2 sets of observations)
      1. [variance](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Variance-Test) (Tests for equality of variances)
   1. [[Platform Management]]: Commands to show and manage the behaviour of SiPy
   1. [[Plugin System]]: How to execute a plugin
1. [[SiPy Scripting]]
1. [[SiPy Kernel for Jupyter Notebook / JupyterLab]]
1. Development Guides
   1. [[How to Develop a Plugin]]
1. [[Wide Dataframe vs Long Dataframe]]
1. [[Releases]]
1. [Contributor's Code of Conduct](https://github.com/mauriceling/sipy/blob/main/CODE_OF_CONDUCT.md#contributor-covenant-code-of-conduct)
1. [[Developers and Contributors]]
1. [[Potential Future Development]]
<!-- 1. [Number of Downloads](https://hanadigital.github.io/grev/?user=mauriceling&repo=sipy)) -->

***
### References

[2] Ambel, W, Ling, MHT. 2026. [SiPy 0.7.0 – R-Based ANOVA and Survival Analyses](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-0.7.0-%E2%80%93-R-Based-ANOVA-and-Survival-Analyses). Open Access Journal of Science 9: 1-5.
> Statistics in Python (SiPy) is a data analysis tool built using Python and integrates analysis from R; yet, aiming to reduce the learning curve need to learn either Python or R. Recently, SiPy version 0.6.0 had been released but is lacking in ANOVA and survival analyses. Here, we extend SiPy version 0.6.0 to version 0.7.0 (codenamed Keropok), released on 05 December 2025, by integrating 8 ANOVA-based methods and 15 survival analysis methods from R.

[1] Tan, NTF, Mugundhan, M, Liu, T, Tan, RYH, Tang, AY, Sim, BJH, Tan, JZH, Ling, MHT. 2025. [SiPy – Bringing Python and R to the End-User in a Plugin-Extensible System](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-%E2%80%93-Bringing-Python-and-R-to-the-End-User-in-a-Plugin-Extensible-System). Medicon Medical Sciences 8(6): 32-41.
> Data / statistical literacy is required for informed participation and better decision making in a literate society, and learning a data analysis tool may enhance the learning of statistical concepts. R and Python are well-known platforms for data analysis but are also difficult to learn even though they may be synergistic. Here, we present SiPy (Statistics in Python) as a data analysis tool built using Python and integrates analysis from R, and extensible using plug-ins. We will describe the architecture of the current version of SiPy, SiPy 0.6.0 codenamed “Otoro-Chutoro Continuum”, with a listing of the 60 available analytical functions across 8 function classes. This is followed by an elaboration of SiPy plugin system where end-users can add functions as plugins, before ending with a description of SiPy’s scripting system catering to modular scripting.
