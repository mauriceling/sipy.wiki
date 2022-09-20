This page lists all the commands available and will be available in SiPy. The commands can be categorized as 
* [data management commands](https://github.com/mauriceling/sipy/wiki/List-of-Commands#data-management) (importing / exporting data from external files)
* [data analysis commands](https://github.com/mauriceling/sipy/wiki/List-of-Commands#data-analysis) (analyzing the data using statistical and machine learning means)
* [platform management commands](https://github.com/mauriceling/sipy/wiki/List-of-Commands#platform-management) (commands to show and manage the behaviour of SiPy).

## [[Data Management]]
1. let (variable assignation)
   1. be (variable assignation from non-existing variables)
      1. frame (assembling a data frame / table variable from existing list data) [in [[Release 0.1.0 (Giant Turtle)]]]
      1. list (assigning variable name to a list / array) [in [[Release 0.1.0 (Giant Turtle)]]]
      1. number (assigning variable name to a number) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. from (variable assignation from existing variables)
1. read (read external data files into a variable)
   1. csv (read data from comma-separated file)
   1. excel (read data from Microsoft Excel workbook) [in [[Release 0.1.0 (Giant Turtle)]]]

## Data Analysis
1. [anova](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA) (Tests to compare means of 2 or more samples)
   1. 1way (1-way ANOVA) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. kruskal (Kruskal-Wallis test, which is a non-parametric version of 1-way ANOVA)
   1. mixed
   1. nway (N-way ANOVA)
   1. rm (repeated measures ANOVA)
   1. welsh
1. [correlate](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate) (Correlate between 2 variables)
   1. pearson
   1. kendall
   1. spearman
1. [describe](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Describe) (Describe the data)
   1. kurtosis (sample kurtosis) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. se (sample standard error) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. skew (sample skew) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. stdev (sample standard deviation) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. variance (sample variance) [in [[Release 0.1.0 (Giant Turtle)]]]
1. [mean](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Mean) (Calculate means of data)
   1. arithmetic (arithmetic mean) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. geometric (geometric mean) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. harmonic (harmonic mean) [in [[Release 0.1.0 (Giant Turtle)]]]
1. [normality](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Normality-Test) (Tests for normality)
   1. jb (Jarque-Bera test) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. kurtosis (normality test based on sample kurtosis) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. shapiro (Shapiro-Wilk test for normality) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. skew (normality test based on sample skew) [in [[Release 0.1.0 (Giant Turtle)]]]
1. [regress](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression) (Relationship between dependent and independent variables)
   1. linear (single or multiple linear regression) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. logistic (logistic regression) [in [[Release 0.1.0 (Giant Turtle)]]]
1. [ttest](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest) (Tests to compare means of 2 samples)
   1. 1s (1-sample t-test) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. 2se (2-samples / independent samples t-test assuming equal variance) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. 2su (2-samples / independent samples t-test assuming unequal variance) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. mwu (Mann-Whitney U-test, also known as Wilconox rank-sum test; which is a non-parametric version of 2-samples t-test)
   1. paired (paired / dependent samples t-test) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. wilcoxon (Wilconox signed-rank test, which is a non-parametric version of paired t-test)
1. [variance](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Variance-Test) (Tests for equality of variances)
   1. barlett (Barlett's test)
   1. fligner (Fligner-Killeen test)
   1. levene (Levene's test)

## [[Platform Management]]
1. show (displaying platform information)
   1. environment (showing environmental variables) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. data (showing data variables) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. history (showing history of command) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. item (showing specific command used and its corresponding results) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. modules (showing available modules) [in [[Release 0.1.0 (Giant Turtle)]]]
   1. result (showing results from commands) [in [[Release 0.1.0 (Giant Turtle)]]]