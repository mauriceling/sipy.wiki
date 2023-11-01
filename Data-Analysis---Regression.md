**Overarching purpose:** Generate the deterministic equation between independent variables and dependent variable.

The following means are implemented:
1. [Simple / Multiple Linear Regression](https://github.com/mauriceling/sipy/wiki/Data-Analysis:-Regression#simple--multiple-linear-regression)
1. [Logistic Regression](https://github.com/mauriceling/sipy/wiki/Data-Analysis:-Regression#logistic-regression)

***

### Simple / Multiple Linear Regression
**Purpose:** Generate the between independent variables $X_i$ and dependent variable Y.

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
**Purpose:** Generate the between independent variables $X_i$ and dependent variable Y, where Y is binary.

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