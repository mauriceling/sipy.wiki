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
* ```correlate bicor {list|series|tuple|vector} <variable name A> <variable name B>```
* ```correlate bicor {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate bicor {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```correlate bicor {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate bicor list x y
```
* From values in list using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate bicor list data=x,y
```
* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate bicor dataframe wide z x y
```
* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate bicor dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### distance
**Purpose:** Determine the distance correlation of 2 sets of observations.

**Commands:** 
* ```correlate distance {list|series|tuple|vector} <variable name A> <variable name B>```
* ```correlate distance {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate distance {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```correlate distance {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate distance list x y
```
* From values in list using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate distance list data=x,y
```
* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate distance dataframe wide z x y
```
* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate distance dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### kendall
**Purpose:** Determine the Kendall $\tau_B$ correlation of 2 sets of observations.

**Commands:** 
* ```correlate kendall {list|series|tuple|vector} <variable name A> <variable name B>```
* ```correlate kendall {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate kendall {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```correlate kendall {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate kendall list x y
```
* From values in list using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate kendall list data=x,y
```
* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate kendall dataframe wide z x y
```
* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate kendall dataframe wide data=z.x,z.y
```
**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### pearson
**Purpose:** Determine the Pearson product-moment correlation of 2 sets of observations.

**Commands:** 
* ```correlate pearson {list|series|tuple|vector} <variable name A> <variable name B>```
* ```correlate pearson {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate pearson {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```correlate pearson {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate pearson list x y
```
* From values in list using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate pearson list data=x,y
```
* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate pearson dataframe wide z x y
```
* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate pearson dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### percbend
**Purpose:** Determine the Percent bend correlation of 2 sets of observations.

**Commands:** 
* ```correlate percbend {list|series|tuple|vector} <variable name A> <variable name B>```
* ```correlate percbend {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate percbend {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```correlate percbend {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate percbend list x y
```
* From values in list using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate percbend list data=x,y
```
* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate percbend dataframe wide z x y
```
* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate percbend dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### skipped 
**Purpose:** Determine the skipped correlation of 2 sets of observations.

**Commands:** 
* ```correlate skipped {list|series|tuple|vector} <variable name A> <variable name B>```
* ```correlate skipped {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate skipped {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```correlate skipped {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate skipped list x y
```
* From values in list using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate skipped list data=x,y
```
* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate skipped dataframe wide z x y
```
* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate skipped dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***

### spearman 
**Purpose:** Determine the Spearman rank-order correlation of 2 sets of observations.

**Commands:** 
* ```correlate spearman {list|series|tuple|vector} <variable name A> <variable name B>```
* ```correlate spearman {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```correlate spearman {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```correlate spearman {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate spearman list x y
```
* From values in list using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
correlate spearman list data=x,y
```
* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate spearman dataframe wide z x y
```
* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
correlate spearman dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument

***
























































