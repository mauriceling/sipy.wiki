**Overarching purpose:** Plotting graphs.

The following means are implemented:
1. [boxplot](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Plotting#boxplot)
1. [hisplot]
1. [scatterplot]

***

### boxplot
**Purpose:** Generating boxplot using [Seaborn](https://seaborn.pydata.org/) 

**Commands:** 
* ```plot boxplot {dataframe|df|frame|table} <variable name> x=<column name> y=<column name>```
* ```plot boxplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name>```
* ```plot boxplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name> hue=<column name> palette=<palette name> ...```

**Examples:**
* Using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let df be dataframe x:x y:y
plot boxplot dataframe df x=x y=y
```
* Using keyword arguments
```
let x be list A,A,A,B,B,B
let y be list 1,2,3,4,5,6
let df be dataframe x:x y:y
plot boxplot dataframe data=df x=x y=y
```

**Implementation:**  Since [[Release 0.9.0 (Chocolate Banana Muffin)]]
