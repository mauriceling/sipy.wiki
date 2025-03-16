**Overarching purpose:** Compare means between 2 or more samples, or determine whether the samples originate from the same population.

The following means are implemented:
1. [1way (1-way ANOVA)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#1way-1-way-anova)
1. kruskal (Kruskal-Wallis test, which is a non-parametric version of 1-way ANOVA)
1. mixed
1. nway (N-way ANOVA)
1. [rm (repeated measures ANOVA)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA#rm-repeated-measures-anova)
1. welsh

***

### 1way (1-way ANOVA)
**Purpose:** Determine whether the samples (Sample 1, Sample 2, ..., Sample N) originate from the same population. $H_o: \mu_1 = \mu_2 = ... = \mu_N$

**Commands:** 
* ```anova 1way {list|series|tuple|vector} <variable name 1> <variable name 2> ... <variable name N>```
* ```anova 1way {dataframe|df|frame|table} <variable name>```

**Examples:**
* ANOVA from list of values using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
anova 1way list X1 X2 X3
```
* ANOVA from list of values using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let X3 be list 3,4,5,6,7,8
anova 1way list data=X1,X2,X3
```

**Examples:**
* ANOVA from dataframe (wide format) using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let z be dataframe X1:X1 X2:X2
anova 1way dataframe wide z
```
* ANOVA from dataframe (wide format) using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let z be dataframe X1:X1 X2:X2
anova 1way dataframe wide data=z
```
**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table}
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### kruskal (Kruskal-Wallis test)
**Purpose:** 

**Commands:** 
* ``````

**Examples:**
* ANOVA from list of values
```
```

**Implementation:** 

***

### mixed
**Purpose:** 

**Commands:** 
* ``````

**Examples:**
* ANOVA from list of values
```
```

**Implementation:** 

***

### nway (N-way ANOVA)
**Purpose:** 

**Commands:** 
* ``````

**Examples:**
* ANOVA from list of values
```
```

**Implementation:** 

***

### rm (repeated measures ANOVA)
**Purpose:** Determine whether there are significant differences between repeated measures of the same subjects.

**Commands:** 
* ```anova rm {dataframe|df|frame|table} wide <variable name>```

**Examples:**
* 1-way repeated measures ANOVA from dataframe (wide) using non-keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let z be dataframe X1:X1 X2:X2
anova rm dataframe wide z
```
* 1-way repeated measures ANOVA from dataframe (wide) using keyword arguments
```
let X1 be list 1,2,3,4,5,6
let X2 be list 2,3,4,5,6,7
let z be dataframe X1:X1 X2:X2
anova rm dataframe wide data=z
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]] for 1-way repeated measures ANOVA on {dataframe|df|frame|table} wide 
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword arguments

***

### welsh
**Purpose:** 

**Commands:** 
* ``````

**Examples:**
* ANOVA from list of values
```
```

**Implementation:** 