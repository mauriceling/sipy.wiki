**Overarching purpose:** Generate the deterministic equation between independent variables and dependent variable.

The following means are implemented:
1. [Simple / Multiple Linear Regression](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#simple--multiple-linear-regression)
1. [Logistic Regression](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#logistic-regression)
1. [Complementary Log-Log Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#complementary-log-log-regression-using-r)
1. [Decision Tree Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#decision-tree-regression-using-r)
1. [Elastic Net Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#elastic-net-regression-using-r)
1. [Gamma Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#gamma-regression-using-r)
1. [Gradient Boosting Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#gradient-boosting-regression-using-r)
1. [Hurdle Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#hurdle-regression-using-r)
1. [Inverse Gaussian Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#inverse-gaussian-regression-using-r)
1. [Lasso Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#lasso-regression-using-r)
1. [Linear Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#linear-regression-using-r)
1. [Multinominal Log-Linear Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#multinominal-log-linear-regression-using-r)
1. [Negative Binomial Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#negative-binomial-regression-using-r)
1. [Poisson Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#poisson-regression-using-r)
1. [Proportional Odds Logistic Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#proportional-odds-logistic-regression-using-r)
1. [Probit Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#probit-regression-using-r)
1. [Quasi-Binomial Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#quasi-binomial-regression-using-r)
1. [Quasi-Poisson Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#quasi-poisson-regression-using-r)
1. [Random Forest Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#random-forest-regression-using-r)
1. [Support Vector Machine Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#support-vector-machine-regression-using-r)
1. [Support Vector Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#support-vector-regression-using-r)
1. [Tweedie Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#tweedie-regression-using-r)
1. [Zero Inflated Count Regression (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression#zero-inflated-count-regression-using-r)

***

### Simple / Multiple Linear Regression
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y.

**Commands:** 
* ```regress linear <dependent variable name> <independent variable name>``` for $Y = \sum \beta_iX_i + c$
* ```regress linear y=<dependent variable name> x=<independent variable name> intercept=<intercept flag>``` for $Y = \sum \beta_iX_i + c$
* ```regress linear <dependent variable name> <independent variable name> False``` for $Y = \sum \beta_iX_i$
* ```regress linear y=<dependent variable name> x=<independent variable name>``` for $Y = \sum \beta_iX_i$ 

**Example:** 
* Simple linear regression using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 2,3,3,5,6,5,8,9
regress linear y x
```
* Simple linear regression using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 2,3,3,5,6,5,8,9
regress linear y=y x=x intercept=yes
```
* Multiple linear regression using non-keyword arguments
```
read excel edata from data/random_5_samples.xlsx Sheet1
let y be list 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15
regress linear y edata
```
* Multiple linear regression using keyword arguments
```
read excel edata from data/random_5_samples.xlsx Sheet1
let y be list 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15
regress linear y=y x=edata intercept=yes
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### Logistic Regression
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is binary.

**Command:** 
* ```regress logistic <dependent variable name> <independent variable name>```
* ```regress logistic y=<dependent variable name> x=<independent variable name>```

**Examples:**
* Logistic regression with one independent variable using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 1,0,1,0,1,0,1,0
regress logistic y x
```
* Logistic regression with one independent variable using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 1,0,1,0,1,0,1,0
regress logistic y=y x=x
```
* Logistic regression with more than one independent variables using non-keyword arguments
```
read excel edata from data/random_5_samples.xlsx Sheet1
let y be list 1,0,1,0,1,0,1,0,1,0,1,0,1,0,1
regress logistic y edata
```
* Logistic regression with more than one independent variables using keyword arguments
```
read excel edata from data/random_5_samples.xlsx Sheet1
let y be list 1,0,1,0,1,0,1,0,1,0,1,0,1,0,1
regress logistic y=y x=edata
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### Complementary Log-Log Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is binary; using glm package.

**Command:** 
* ```rregress {cloglog|cll} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress cloglog data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Decision Tree Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using rpart package.

**Command:** 
* ```rregress {decision_tree|dt} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress decision_tree data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Elastic Net Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using glmnet package.

**Command:** 
* ```rregress {elasticnet|elastic|enet} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress elasticnet data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Gamma Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using glm package.

**Command:** 
* ```rregress gamma data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress gamma data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Gradient Boosting Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using gbm package.

**Command:** 
* ```rregress {gradient_boosting|gb} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress gradient_boosting data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Hurdle Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is binary; using pscl package.

**Command:** 
* ```rregress hurdle data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress hurdle data=df y=yB x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Inverse Gaussian Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using glm package.

**Command:** 
* ```rregress {inversegaussian|igaussian} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress inversegaussian data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Lasso Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using glmnet.

**Command:** 
* ```rregress lasso data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress lasso data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Linear Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using lm package.

**Command:** 
* ```rregress lm data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress lm data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Multinomial Log-Linear Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is categorical; using nnet package.

**Command:** 
* ```rregress multinom data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress multinom data=df y=yC x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Negative Binomial Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is binary; using MASS package.

**Command:** 
* ```rregress negbinom data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress negbinom data=df y=yB x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Poisson Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is binary; using glm package.

**Command:** 
* ```rregress poisson data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress poisson data=df y=yB x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Proportional Odds Logistic Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is categorical; using MASS package.

**Command:** 
* ```rregress polr data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress polr data=df y=yC x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Probit Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is binary; using glm package.

**Command:** 
* ```rregress probit data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress probit data=df y=yB x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Quasi-Binomial Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is binary; using glm package.

**Command:** 
* ```rregress {quasibinom|qbinom|qb} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress quasibinom data=df y=yB x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Quasi-Poisson Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using glm package.

**Command:** 
* ```rregress {quasipoisson|qpoisson|qp} data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress quasipoisson data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Random Forest Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using randomForest package.

**Command:** 
* ```rregress randomforest data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress randomforest data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Support Vector Machine Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using e1071 package.

**Command:** 
* ```rregress svm data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress svm data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Support Vector Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using e1071 package.

**Command:** 
* ```rregress svr data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress svr data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Tweedie Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is continuous; using statmod package.

**Command:** 
* ```rregress tweedie data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress tweedie data=df y=yN x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

***

### Zero Inflated Count Regression (Using R)
**Purpose:** Generate the regression between independent variables $X_i$ and dependent variable Y, where Y is binary; using pscl package.

**Command:** 
* ```rregress zeroinfl data=<dataframe> y=<dependent variable> x=<independent variable 1>,<independent variable 2>, ..., <independent variable n>```

**Examples:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
rregress zeroinfl data=df y=yB x=x1,x2,x3,x4,x5
```
**Implementation:** 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

