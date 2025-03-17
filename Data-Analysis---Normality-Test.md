**Overarching purpose:** Performs normality test on data to determine whether the data sample originates from a normally distributed population.

The following are implemented:
1. [kurtosis](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Normality-Test#kurtosis)
1. [jarquebera](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Normality-Test#jarquebera)
1. [shapirowilk](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Normality-Test#shapirowilk)
1. [skewtest](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Normality-Test#skewtest)

***

### kurtosis

**Purpose:** Evaluate whether the data sample originates from a normally distributed population using kurtosis.

**Commands:** 
* ```normality kurtosis <variable name>```
* ```normality kurtosis data=<variable name>```

**Example:**
* Kurtosis test from list
```
let x be list 2,3,4,5,6,7,8,9
normality kurtosis x
normality kurtosis data=x
```
* Kurtosis test from dataframe
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
normality kurtosis z
normality kurtosis data=z
```

**Implementation:** 
* Since [[Release 0.2.0 (Chicken Rice)]] for list
* Since [[Release 0.3.0 (Durian)]] for dataframe
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### jarquebera

**Purpose:** Evaluate whether the data sample originates from a normally distributed population using Jarque Bera test.

**Note:** If variable is a data frame, it will perform Jarque Bera test on all values within the data frame.

**Commands:** 
* ```normality {jarquebera|jb} <variable name>```
* ```normality {jarquebera|jb} data=<variable name>```

**Example:**
* Jarque Bera test from list
```
let x be list 2,3,4,5,6,7,8,9
normality jarquebera x
normality jarquebera data=x
```
* Jarque Bera test from data frame
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
normality jarquebera z
normality jarquebera data=z
```

**Implementation:** 
* Since [[Release 0.2.0 (Chicken Rice)]] for list
* Since [[Release 0.3.0 (Durian)]] for dataframe
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### shapirowilk

**Purpose:** Evaluate whether the data sample originates from a normally distributed population using Shapiro-Wilk test.

**Note:** If variable is a data frame, it will perform Shapiro-Wilk test on all values within the data frame.

**Commands:** 
* ```normality {shapirowilk|sw} <variable name>```
* ```normality {shapirowilk|sw} data=<variable name>```

**Example:**
* Shapiro-Wilk test from list
```
let x be list 2,3,4,5,6,7,8,9
normality shapirowilk x
normality shapirowilk data=x
```
* Shapiro-Wilk test from data frame
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
normality shapirowilk z
normality shapirowilk data=z
```

**Implementation:** 
* Since [[Release 0.2.0 (Chicken Rice)]] for list
* Since [[Release 0.3.0 (Durian)]] for dataframe
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### skew

**Purpose:** Evaluate whether the data sample originates from a normally distributed population using skew.

**Note:** If variable is a data frame, it will perform skew test on all values within the data frame.

**Commands:** 
* ```normality skewtest <variable name>```
* ```normality skewtest data=<variable name>```

**Example:**
* Skew test from list
```
let x be list 2,3,4,5,6,7,8,9
normality skewtest x
normality skewtest data=x
```
* Skew test from data frame
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
normality skewtest z
normality skewtest data=z
```

**Implementation:** 
* Since [[Release 0.2.0 (Chicken Rice)]] for list
* Since [[Release 0.3.0 (Durian)]] for dataframe
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument