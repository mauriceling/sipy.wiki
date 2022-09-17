**Overarching purpose:** Generate the deterministic equation between independent variables and dependent variable.

The following means are implemented:
1. [Simple / Multiple Linear Regression](https://github.com/mauriceling/sipy/wiki/Data-Analysis:-Regression#simple--multiple-linear-regression)
1. [Logistic Regression](https://github.com/mauriceling/sipy/wiki/Data-Analysis:-Regression#logistic-regression)

***

### Simple / Multiple Linear Regression
**Purpose:** Generate the between independent variables $X_i$ and dependent variable Y.

**Commands:** 
* ```regress linear <dependent variable name> <independent variable name>``` for $Y = \sum \beta_iX_i + c$
* ```regress linear <dependent variable name> <independent variable name> False``` for $Y = \sum \beta_iX_i$

**Example:** 
* Simple linear regression 
```
let x be list 2,3,4,5,6,7,8,9
let y be list 2,3,3,5,6,5,8,9
regress linear y x
```
* Multiple linear regression 
```
read excel edata from data/random_5_samples.xlsx Sheet1
let y be list 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15
regress linear y edata
```

**Implementation:** Since [[Release 0.1.0 (Giant Turtle)]]

***

### Logistic Regression
**Purpose:** Generate the between independent variables $X_i$ and dependent variable Y, where Y is binary.

**Command:** ```regress logistic <dependent variable name> <independent variable name>```

**Examples:**
* Logistic regression with one independent variable
```
let x be list 2,3,4,5,6,7,8,9
let y be list 2,3,3,5,6,5,8,9
regress logistic y x
```
* Logistic regression with more than one independent variables
```
read excel edata from data/random_5_samples.xlsx Sheet1
let y be list 1,0,1,0,1,0,1,0,1,0,1,0,1,0,1
regress logistic y edata
```

**Implementation:** Since [[Release 0.1.0 (Giant Turtle)]]