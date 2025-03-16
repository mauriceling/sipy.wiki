**Overarching purpose:** Compare means between 2 samples, or determine whether the 2 samples originate from the same population.

The following means are implemented:
1. [1s (1-sample t-test)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest#1s-1-sample-t-test)
1. [2se (2-samples / independent samples t-test assuming equal variance)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest#2se-2-samples--independent-samples-t-test-assuming-equal-variance)
1. [2su (2-samples / independent samples t-test assuming unequal variance)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest#2su-2-samples--independent-samples-t-test-assuming-unequal-variance)
1. [mwu (Mann-Whitney U-test, also known as Wilconox rank-sum test; which is a non-parametric version of 2-samples t-test)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest#mwu-mann-whitney-u-test)
1. [paired (paired / dependent samples t-test)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest#paired-paired--dependent-samples-t-test)
1. [tost (two one-sided test)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest#tost-two-one-sided-test)
1. [wilcoxon](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest#wilcoxon-wilconox-signed-rank-test) (Wilconox signed-rank test, which is a non-parametric version of paired t-test)

***

### 1s (1-sample t-test)
**Purpose:** Determine whether the sample originates from a population with a specific population mean. $H_o: \mu = 5$ assuming the population mean is 5. 

**Commands:** 
* ```ttest 1s {list|series|tuple|vector} <variable name> <population mean>```
* ```ttest 1s {list|series|tuple|vector} data=<variable name> mu=<population mean>```
* ```ttest 1s {dataframe|df|frame|table} wide <variable name> <series name> <population mean>```
* ```ttest 1s {dataframe|df|frame|table} wide data=<variable name>.<series name> mu=<population mean>```

**Examples:**
* t-test from list of values using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
ttest 1s list x 4
```

* t-test from list of values using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
ttest 1s list data=x mu=4
```

* t-test from values in dataframe (wide) using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest 1s dataframe wide z x 5
```

* t-test from values in dataframe (wide) using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest 1s dataframe wide data=z.x mu=5
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table} wide
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments 

***

### 2se (2-samples / independent samples t-test assuming equal variance)
**Purpose:** Determine whether the 2 sample (A and B) originates from the same population using 2-samples t-test assuming equal variance. $H_o: \mu_A = \mu_B$. 

**Commands:** 
* ```ttest 2se {list|series|tuple|vector} <variable name A> <variable name B>```
* ```ttest 2se {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```ttest 2se {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```ttest 2se {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* t-test from list of values using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest 2se list x y
```

* t-test from list of values using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest 2se list data=x,y
```

* t-test from values in dataframe (wide) using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest 2se dataframe wide z x y
```

* t-test from values in dataframe (wide) using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest 2se dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table} wide
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### 2su (2-samples / independent samples t-test assuming unequal variance)
**Purpose:** Determine whether the 2 sample (A and B) originates from the same population using 2-samples t-test assuming unequal variance. $H_o: \mu_A = \mu_B$. 

**Commands:** 
* ```ttest 2su {list|series|tuple|vector} <variable name A> <variable name B>```
* ```ttest 2su {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```ttest 2su {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```ttest 2su {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* t-test from list of values using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest 2su list x y
```

* t-test from list of values using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest 2su list data=x,y
```

* t-test from values in dataframe (wide) using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest 2su dataframe wide z x y
```

* t-test from values in dataframe (wide) using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest 2su dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table} wide
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### mwu (Mann-Whitney U-test)
**Purpose:** Determine whether the 2 sample (A and B) originates from the same population without assuming normal distribution. Mann-Whitney U-test is a non-parametric equivalent of 2-samples t-test. Mann-Whitney U-test is also known as Mann–Whitney–Wilcoxon, Wilcoxon rank-sum test, or Wilcoxon–Mann–Whitney test.

**Commands:** 
* ```ttest mwu {list|series|tuple|vector} <variable name A> <variable name B>```
* ```ttest mwu {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```ttest mwu {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```ttest mwu {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* Mann-Whitney U-test from list of values using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest mwu list x y
```

* Mann-Whitney U-test from list of values using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest mwu list data=x,y
```

* Mann-Whitney U-test from values in dataframe (wide) using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest mwu dataframe wide z x y
```

* Mann-Whitney U-test from values in dataframe (wide) using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest mwu dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]] for non-keyword arguments
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### paired (paired / dependent samples t-test)
**Purpose:** Determine whether is there significant differences between the 2 paired sample (A and B). $H_o: \mu_difference = 0$. 

**Commands:** 
* ```ttest paired {list|series|tuple|vector} <variable name A> <variable name B>```
* ```ttest paired {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```ttest paired {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```ttest paired {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* t-test from list of values using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest paired list x y
```

* t-test from list of values using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest paired list data=x,y
```

* t-test from values in dataframe (wide) using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest paired dataframe wide z x y
```

* t-test from values in dataframe (wide) using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest paired dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]] for {list|series|tuple|vector}
* Since [[Release 0.3.0 (Durian)]] for {dataframe|df|frame|table} wide
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### tost (two one-sided test)
**Purpose:** Perform two one-sided test for equivalence.

**Commands:** 
* ```ttest tost {list|series|tuple|vector} <variable name A> <variable name B>```
* ```ttest tost {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```ttest tost {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```ttest tost {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* TOST from list of values using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest tost list x y
```

* TOST from list of values using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest tost list data=x,y
```

* TOST from values in dataframe (wide) using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest tose dataframe wide z x y
```
* TOST from values in dataframe (wide) using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest tost dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]] for non-keyword arguments
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

***

### wilcoxon (Wilconox signed-rank test)
**Purpose:** Determine whether there are significant differences between the 2 paired sample (A and B) without assuming normal distribution. Wilcoxon signed-rank test is a non-parametric equivalent of paired t-test.

**Commands:** 
* ```ttest wilcoxon {list|series|tuple|vector} <variable name A> <variable name B>```
* ```ttest wilcoxon {list|series|tuple|vector} data=<variable name A>,<variable name B>```
* ```ttest wilcoxon {dataframe|df|frame|table} wide <variable name> <series name A> <series name B>```
* ```ttest wilcoxon {dataframe|df|frame|table} wide data=<variable name>.<series name A>,<variable name>.<series name B>```

**Examples:**
* Wilcoxon Signed-Rank test from list of values using non-keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest wilcoxon list x y
```

* Wilcoxon Signed-Rank test from list of values using keyword arguments
```
let x be list 2,3,4,5,6,7,8,9
let y be list 3,4,5,6,7,8,9,10
ttest wilcoxon list data=x,y
```

* Wilcoxon Signed-Rank test from values in dataframe (wide) using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest wilcoxon dataframe wide z x y
```
* Wilcoxon Signed-Rank test from values in dataframe (wide) using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
ttest wilcoxon dataframe wide data=z.x,z.y
```

**Implementation:** 
* Since [[Release 0.4.0 (Bubble Tea)]] for non-keyword arguments
* Since [[Release 0.5.0 (Watermelon)]] for keyword arguments

