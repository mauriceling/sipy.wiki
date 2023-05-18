The following correlations are implemented:
1. [bicor](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate#bicor) (Biweight midcorrelation)
1. [distance](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate#distance) (Distance correlation)
1. [kendall](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate#kendall) (Kendall $\tau_B$ correlation
1. [pearson](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate#pearson) (Pearson product-moment correlation)
1. [percbend](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate#percbend) (Percentage bend correlation)
1. [skipped](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate#skipped) (Skipped correlation)
1. [spearman](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate#spearman) (Spearman rank-order correlation)_

***

### bicor
**Purpose:** Determine the biweight midcorrelation of 2 sets of observations.

**Commands:** 
* ```correlate bicor {list|series|tuple|vector} <variable name> <population mean>```
* ```correlate bicor {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate bicor list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate bicor dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### distance
**Purpose:** Determine the distance correlation of 2 sets of observations.

**Commands:** 
* ```correlate distance {list|series|tuple|vector} <variable name> <population mean>```
* ```correlate distance {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate distance list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate distance dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### kendall
**Purpose:** Determine the Kendall $\tau_B$ correlation of 2 sets of observations.

**Commands:** 
* ```correlate kendall {list|series|tuple|vector} <variable name> <population mean>```
* ```correlate kendall {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate kendall list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate kendall dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### pearson
**Purpose:** Determine the Pearson product-moment correlation of 2 sets of observations.

**Commands:** 
* ```correlate pearson {list|series|tuple|vector} <variable name> <population mean>```
* ```correlate pearson {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate pearson list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate pearson dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### percbend
**Purpose:** Determine the Percent bend correlation of 2 sets of observations.

**Commands:** 
* ```correlate percbend {list|series|tuple|vector} <variable name> <population mean>```
* ```correlate percbend {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate percbend list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate percbend dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### skipped 
**Purpose:** Determine the skipped correlation of 2 sets of observations.

**Commands:** 
* ```correlate skipped {list|series|tuple|vector} <variable name> <population mean>```
* ```correlate skipped {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate skipped list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate skipped dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### spearman 
**Purpose:** Determine the Spearman rank-order correlation of 2 sets of observations.

**Commands:** 
* ```correlate spearman {list|series|tuple|vector} <variable name> <population mean>```
* ```correlate spearman {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate spearman list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate spearman dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***
























































