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
* ```compute_effsize AUC {list|series|tuple|vector} <variable name A> <variable name B>```
* ```compute_effsize AUC {list|series|tuple|vector} data=<variable name A>,<variable name B>``` 
* ```compute_effsize AUC {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```compute_effsize AUC {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize auc list x y
```

* From values in list using keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize auc list data=x,y
```

* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize auc dataframe wide z x y
```

* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize auc dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### CLES
**Purpose:** Determine the effect size of 2 sets of observations using common language effect size.

**Commands:** 
* ```compute_effsize CLES {list|series|tuple|vector} <variable name A> <variable name B>```
* ```compute_effsize CLES {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize CLES {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```compute_effsize CLES {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize cles list x y
```

* From values in list using keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize cles list data=x,y
```

* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize cles dataframe wide z x y
```

* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize cles dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### cohen
**Purpose:** Determine the effect size of 2 sets of observations using Cohen D.

**Commands:** 
* ```compute_effsize cohen {list|series|tuple|vector} <variable name A> <variable name B>```
* ```compute_effsize cohen {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize cohen {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```compute_effsize cohen {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize cohen list x y
```

* From values in list using keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize cohen list data=x,y
```

* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize cohen dataframe wide z x y
```

* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize cohen dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### eta-square
**Purpose:** Determine the effect size of 2 sets of observations using eta-square.

**Commands:** 
* ```compute_effsize eta-square {list|series|tuple|vector} <variable name A> <variable name B>```
* ```compute_effsize eta-square {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize eta-square {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```compute_effsize eta-square {dataframe|df|frame|table} data=wide <variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize eta-square list x y
```

* From values in list using keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize eta-square list data=x,y
```

* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize eta-square dataframe wide z x y
```

* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize eta-square dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### hedges
**Purpose:** Determine the effect size of 2 sets of observations using Hedges g.

**Commands:** 
* ```compute_effsize hedges {list|series|tuple|vector} <variable name A> <variable name B>```
* ```compute_effsize hedges {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize hedges {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```compute_effsize hedges {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize hedges list x y
```

* From values in list using keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize hedges list data=x,y
```

* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize hedges dataframe wide z x y
```

* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize hedges dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### none
**Purpose:** Determine the effect size of 2 sets of observations using none.

**Commands:** 
* ```compute_effsize none {list|series|tuple|vector} <variable name A> <variable name B>```
* ```compute_effsize none {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize none {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```compute_effsize none {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize none list x y
```

* From values in list using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize none list data=x,y
```

* From values in dataframe (wide) using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize none dataframe wide z x y
```

* From values in dataframe (wide) using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize none dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### odds-ratio
**Purpose:** Determine the effect size of 2 sets of observations using odds ratio.

**Commands:** 
* ```compute_effsize odds-ratio {list|series|tuple|vector} <variable name A> <variable name B>```
* ```compute_effsize odds-ratio {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize odds-ratio {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```compute_effsize odds-ratio {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize odds-ratio list x y
```

* From values in list using keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize odds-ratio list data=x,y
```

* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize odds-ratio dataframe wide z x y
```

* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize odds-ratio dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### r
**Purpose:** Determine the effect size of 2 sets of observations using Pearson correlation.

**Commands:** 
* ```compute_effsize r {list|series|tuple|vector} <variable name A> <variable name B>```
* ```compute_effsize r {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```compute_effsize r {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```compute_effsize r {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* From values in list using non-keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize r list x y
```

* From values in list using keyword argument
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
compute_effsize r list data=x,y
```

* From values in dataframe (wide) using non-keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize r dataframe wide z x y
```

* From values in dataframe (wide) using keyword argument
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
compute_effsize r dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

























































