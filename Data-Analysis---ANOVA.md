**Overarching purpose:** Compare means between 2 or more samples, or determine whether the samples originate from the same population.

The following means are implemented:
1. [1way (1-way ANOVA)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#1way-1-way-anova)
1. [ancova](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#ancova-using-r)
1. [anova](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#anova-using-r)
1. [friedman](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#friedman-friedman-test-using-r)
1. [kruskal (Kruskal-Wallis test, which is a non-parametric version of 1-way ANOVA)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#kruskal-kruskal-wallis-test-using-r)
1. [mancova](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#mancova-using-r)
1. [manova](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#manova-using-r)
1. mixed
1. nway (N-way ANOVA)
1. [permutation](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#permutation-using-r)
1. [rm (repeated measures ANOVA)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#rm-repeated-measures-anova)
1. [welch](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#welch-using-r)

***

### 1way (1-way ANOVA)
**Purpose:** Determine whether the samples (Sample 1, Sample 2, ..., Sample N) originate from the same population. $H_o: \mu_1 = \mu_2 = ... = \mu_N$

**Commands:** 
* ```anova 1way {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```
* ```anova 1way {dataframe|df|frame|table} <variable name>```

**Examples:**
* ANOVA from list of values using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
anova 1way list X1 X2 X3
```
* ANOVA from list of values using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
anova 1way list data=X1,X2,X3
```

**Examples:**
* ANOVA from dataframe (wide format) using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let z be dataframe X1:X1 X2:X2
anova 1way dataframe wide z
```
* ANOVA from dataframe (wide format) using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let z be dataframe X1:X1 X2:X2
anova 1way dataframe wide data=z
```
**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table}
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### ancova (Using R)
**Purpose:** Performs Analysis of Covariance

**Commands:** 
* ```ranova ancova data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> covariates=<covariate 1>,<covariate 2>, ..., <covariate 3> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

**Examples:**
* From data frame
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB yC:yC x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
ranova ancova data=df y=yN x=yB,yC covariates=x1,x2 posthoc=lsd
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
ranova ancova data=surdata y=age x=stage covariates=biomarker_baseline posthoc=lsd
ranova ancova data=surdata y=age x=stage covariates=biomarker_baseline,qol_baseline posthoc=lsd
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### anova (Using R)
**Purpose:** Performs Analysis of Variance

**Commands:** 
* ```ranova anova data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

**Examples:**
* From data frame
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB yC:yC x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
ranova anova data=df y=yN x=yC posthoc=lsd
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
ranova anova data=surdata y=age x=stage posthoc=lsd
ranova anova data=surdata y=age x=stage,sex posthoc=lsd,tukey
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### friedman (friedman test) (Using R)
**Purpose:** Performs Friedman test

**Commands:** 
* ```ranova friedman data=<dataframe> y=<dependent variable> x=<independent variable> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

**Examples:**
* From data frame
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB yC:yC x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
ranova friedman data=df y=yN x=yC posthoc=lsd
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
ranova friedman data=surdata y=age x=stage posthoc=lsd
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### kruskal (Kruskal-Wallis test) (Using R)
**Purpose:** Performs Kruskal-Wallis test

**Commands:** 
* ```ranova kruskal data=<dataframe> y=<dependent variable> x=<independent variable> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

**Examples:**
* From data frame
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB yC:yC x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
ranova kruskal data=df y=yN x=yC posthoc=lsd
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
ranova kruskal data=surdata y=age x=stage posthoc=lsd
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### manova (Using R)
**Purpose:** Performs multiple Analysis of Variance

**Commands:** 
* ```ranova manova data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

**Examples:**
* From data frame
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB yC:yC x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
ranova manova data=df y=yN,yB x=yC posthoc=perm
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
ranova manova data=surdata y=age,biomarker_baseline x=stage posthoc=lsd
ranova manova data=surdata y=age,biomarker_baseline x=stage,sex posthoc=lsd,tukey
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### mancova (Using R)
**Purpose:** Performs multiple Analysis of Covariance

**Commands:** 
* ```ranova mancova data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> covariates=<covariate 1>,<covariate 2>, ..., <covariate 3> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

**Examples:**
* From data frame
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB yC:yC x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
ranova mancova data=df y=yN,yB x=yC covariates=x1,x2 posthoc=perm
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
ranova mancova data=surdata y=age,time_months x=stage covariates=biomarker_baseline posthoc=lsd
ranova mancova data=surdata y=age,time_months x=stage,sex covariates=biomarker_baseline,qol_baseline posthoc=lsd,tukey
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### mixed
**Purpose:** 

**Commands:** 
* ``````

**Examples:**
* ANOVA from list of values
```
```

**Implementation:** 

***

### nway (N-way ANOVA)
**Purpose:** 

**Commands:** 
* ``````

**Examples:**
* ANOVA from list of values
```
```

**Implementation:** 

***

### permutation (Using R)
**Purpose:** Performs permutation test for 2 or more samples

**Commands:** 
* ```ranova permutation data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

**Examples:**
* From data frame
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB yC:yC x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
ranova permutation data=df y=yN x=yC posthoc=wilconox
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
ranova permutation data=surdata y=age x=stage posthoc=wilcoxon
ranova permutation data=surdata y=age x=stage,sex posthoc=wilcoxon,tukey
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### rm (repeated measures ANOVA)
**Purpose:** Determine whether there are significant differences between repeated measures of the same subjects.

**Commands:** 
* ```anova rm {dataframe|df|frame|table} wide <variable name>```

**Examples:**
* 1-way repeated measures ANOVA from dataframe (wide) using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let z be dataframe X1:X1 X2:X2
anova rm dataframe wide z
```
* 1-way repeated measures ANOVA from dataframe (wide) using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let z be dataframe X1:X1 X2:X2
anova rm dataframe wide data=z
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]] for 1-way repeated measures ANOVA on {dataframe|df|frame|table} wide 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### welch (Using R)
**Purpose:** Performs Welch test for 2 or more samples

**Commands:** 
* ```ranova welch data=<dataframe> y=<dependent variable> x=<independent variable> [posthoc=<posthoc test 1>,<posthoc test 2>, ..., <posthoc test 3>] [plots=<plots 1>, <plots 2>, ..., <plots 3>]```

**Examples:**
* From data frame
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB yC:yC x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
ranova welch data=df y=yN x=yC posthoc=pairwise
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
ranova welch data=surdata y=age x=stage posthoc=pairwise
```

**Implementation:** [[Release 0.7.0 (Keropok)]]