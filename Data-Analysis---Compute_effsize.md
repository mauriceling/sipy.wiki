The following correlations are implemented:

1. [AUC](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize#auc) (Area under the curve)
1. [CLES](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize#cles) (Common language effect size)
1. [cohen](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize#cohen) (Cohen D)
1. [eta-square](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize#eta-square) (Eta square)
1. [hedges](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize#hedges) (Hedges g)
1. [none](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize#none)
1. [odds-ratio](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize#odd-ratio) (Odds ratio)
1. [r](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize#r) (Pearson correlation)

***

### AUC
**Purpose:** Determine the effect size of 2 sets of observations using area under the curve.

**Commands:** 
* ```compute_effsize auc {list|series|tuple|vector} <variable name> <population mean>```
* ```compute_effsize auc {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize auc list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize auc dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### CLES
**Purpose:** Determine the effect size of 2 sets of observations using common language effect size.

**Commands:** 
* ```compute_effsize cles {list|series|tuple|vector} <variable name> <population mean>```
* ```compute_effsize cles {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize cles list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize cles dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### cohen
**Purpose:** Determine the effect size of 2 sets of observations using Cohen D.

**Commands:** 
* ```compute_effsize cohen {list|series|tuple|vector} <variable name> <population mean>```
* ```compute_effsize cohen {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize cohen list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize cohen dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### eta-square
**Purpose:** Determine the effect size of 2 sets of observations using eta-square.

**Commands:** 
* ```compute_effsize eta-square {list|series|tuple|vector} <variable name> <population mean>```
* ```compute_effsize eta-square {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize eta-square list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize eta-square dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### hedges
**Purpose:** Determine the effect size of 2 sets of observations using Hedges g.

**Commands:** 
* ```compute_effsize hedges {list|series|tuple|vector} <variable name> <population mean>```
* ```compute_effsize hedges {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize hedges list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize hedges dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### none
**Purpose:** Determine the effect size of 2 sets of observations using none.

**Commands:** 
* ```compute_effsize none {list|series|tuple|vector} <variable name> <population mean>```
* ```compute_effsize none {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize none list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize none dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### odds-ratio
**Purpose:** Determine the effect size of 2 sets of observations using odds ratio.

**Commands:** 
* ```compute_effsize odds-ratio {list|series|tuple|vector} <variable name> <population mean>```
* ```compute_effsize odds-ratio {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize odds-ratio list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize odds-ratio dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

### r
**Purpose:** Determine the effect size of 2 sets of observations using Pearson correlation.

**Commands:** 
* ```compute_effsize r {list|series|tuple|vector} <variable name> <population mean>```
* ```compute_effsize r {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```

**Examples:**
* From values in list
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize r list x y
```

* From values in dataframe (wide)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize r dataframe wide z x y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]

***

























































