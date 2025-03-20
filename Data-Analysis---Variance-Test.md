**Overarching purpose:** Compare whether the variances / standard deviation of multiple sames can be assumed equal.

The following means are implemented:
1. [bartlett (Bartlett's test)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Variance-Test#bartlett-bartletts-test)
1. [fligner (Fligner-Killeen's test)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Variance-Test#fligner-fligner-killeens-test)
1. [levene (Levene's test)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Variance-Test#levene-levenes-test)

***

### bartlett (Bartlett's test)
**Purpose:** Determine whether the samples (Sample 1, Sample 2, ..., Sample N) originate from the same population. $H_o: \sigma_1 = \sigma_2 = ... = \sigma_N$

**Commands:** 
* ```variance bartlett {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```
* ```variance bartlett {list|series|tuple|vector} data=<variable name 1>,<variable name 2>, ... ,<variable name N>```
* ```variance bartlett {dataframe|df|frame|table} wide <variable name>```
* ```variance bartlett {dataframe|df|frame|table} wide data=<variable name>```

**Examples:**
* Bartlett's test from list of values using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
variance bartlett list X1 X2 X3
```

* Bartlett's test from list of values using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
variance bartlett list data=X1,X2,X3
```

* Bartlett's test from dataframe wide using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
variance bartlett frame wide z
```

* Bartlett's test from dataframe wide using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
variance bartlett frame wide data=z
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table} wide
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### fligner (Fligner-Killeen's test)
**Purpose:** Determine whether the samples (Sample 1, Sample 2, ..., Sample N) originate from the same population. $H_o: \sigma_1 = \sigma_2 = ... = \sigma_N$

**Commands:** 
* ```variance fligner {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```
* ```variance fligner {list|series|tuple|vector} data=<variable name 1>,<variable name 2>, ... ,<variable name N>```
* ```variance fligner {dataframe|df|frame|table} wide <variable name>```
* ```variance fligner {dataframe|df|frame|table} wide data=<variable name>```

**Examples:**
* Fligner-Killeen's test from list of values using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
variance fligner list X1 X2 X3
```

* Fligner-Killeen's test from list of values using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
variance fligner list data=X1,X2,X3
```

* Fligner-Killeen's test from dataframe wide using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
variance fligner frame wide z
```

* Fligner-Killeen's test from dataframe wide using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
variance fligner frame wide data=z
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table} wide
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### levene (Levene's test)
**Purpose:** Determine whether the samples (Sample 1, Sample 2, ..., Sample N) originate from the same population. $H_o: \sigma_1 = \sigma_2 = ... = \sigma_N$

**Commands:** 
* ```variance levene {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```
* ```variance levene {list|series|tuple|vector} data=<variable name 1>,<variable name 2>, ... ,<variable name N>```
* ```variance levene {dataframe|df|frame|table} wide <variable name>```
* ```variance levene {dataframe|df|frame|table} wide data=<variable name>```

**Examples:**
* Levene's test from list of values using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
variance levene list X1 X2 X3
```

* Levene's test from list of values using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
variance levene list data=X1,X2,X3
```

* Levene's test from dataframe wide using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
variance levene frame wide z
```

* Levene's test from dataframe wide using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
let z be dataframe X1:X1 X2:X2 X3:X3
variance levene frame wide data=z
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table} wide
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments