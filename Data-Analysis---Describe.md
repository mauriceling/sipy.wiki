**Overarching purpose:** Calculate descriptive statistics, other than means, of a given data set.

The following are implemented:
1. [kurtosis](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Describe#kurtosis)
1. [se](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Describe#se)
1. [skew](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Describe#skew)
1. [stdev](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Describe#stdev)
1. [variance](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Describe#variance)

***

### kurtosis

**Purpose:** Calculate the sample kurtosis of a given data set.

**Commands:** 
* ```describe {kurtosis|kurt} <variable name>```
* ```describe {kurtosis|kurt} data=<variable name>```

**Example:**
```
let x be list 2,3,4,5,6,7,8,9
describe kurtosis x
describe kurtosis data=x
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### se

**Purpose:** Calculate the sample standard error of a given data set.

**Note:** If variable is a data frame, it will calculate standard error on all values within the data frame.

**Commands:** 
* ```describe se <variable name>```
* ```describe se data=<variable name>```

**Example:**
* Standard error from list
```
let x be list 2,3,4,5,6,7,8,9
describe se x
describe se data=x
```
* Standard error from data frame
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
describe se z
describe se data=z
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### skew

**Purpose:** Calculate the sample skew of a given data set.

**Commands:** 
* ```describe {skew|sk} <variable name>```
* ```describe {skew|sk} data=<variable name>```

**Example:**
```
let x be list 2,3,4,5,6,7,8,9
describe skew x
describe skew data=x
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### stdev

**Purpose:** Calculate the sample standard deviation of a given data set.

**Commands:** 
* ```describe {stdev|stdev.s|sd|s} <variable name>```
* ```describe {stdev|stdev.s|sd|s} data=<variable name>```

**Example:**
```
let x be list 2,3,4,5,6,7,8,9
describe stdev x
describe stdev data=x
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### variance

**Purpose:** Calculate the sample variance of a given data set.

**Commands:** 
* ```describe {var|var.s} <variable name>```
* ```describe {var|var.s} data=<variable name>```

**Example:**
```
let x be list 2,3,4,5,6,7,8,9
describe var x
describe var data=x
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* * Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument