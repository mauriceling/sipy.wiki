**Overarching purpose:** Plotting graphs.

The following means are implemented:
1. [boxplot](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Plotting#boxplot)
1. [heatmap](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Plotting#heatmap)
1. [histplot](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Plotting#histplot)
1. [regplot](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Plotting#regplot)
1. [scatterplot](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Plotting#scatterplot)

***

### boxplot
**Purpose:** Generating box plot using [Seaborn](https://seaborn.pydata.org/) 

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

***

### boxplot
**Purpose:** Generating correlation heatmap using [Seaborn](https://seaborn.pydata.org/) 

**Commands:** 
* ```plot heatmap {dataframe|df|frame|table} <variable name> x=<column name> y=<column name>```
* ```plot heatmap {dataframe|df|frame|table} data=<variable name>```
* ```plot heatmap {dataframe|df|frame|table} data=<variable name> ...```

**Examples:**
* Using non-keyword arguments
```
read excel surdata from data/survival_dataset.xlsx data
plot heatmap dataframe surdata
```
* Using keyword arguments
```
read excel surdata from data/survival_dataset.xlsx data
plot heatmap dataframe data=surdata
```

**Implementation:**  Since [[Release 0.9.0 (Chocolate Banana Muffin)]]

***

### histplot
**Purpose:** Generating histogram using [Seaborn](https://seaborn.pydata.org/) 

**Commands:** 
* ```plot histplot {list|series|tuple|vector} <variable name>```
* ```plot histplot {list|series|tuple|vector} data=<variable name>```
* ```plot histplot {list|series|tuple|vector} data=<variable name> bins=<int> kde=<bool> ...```
* ```plot histplot {dataframe|df|frame|table} data=<variable name>.<column name> bins=<int> kde=<bool> ...```

**Examples:**
* Using non-keyword arguments (for list)
```
let x be list 1,2,3,4,5,6,7,8,9
plot histplot list x
```
* Using keyword arguments (for list)
```
let x be list 1,2,3,4,5,6,7,8,9
plot histplot list data=x
plot histplot list data=x bins=20 kde=true
```
* Using keyword arguments (for data frame)
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let df be dataframe x:x y:y
plot histplot dataframe data=df.x
plot histplot dataframe data=df.y bins=10 kde=true
```

**Implementation:**  Since [[Release 0.9.0 (Chocolate Banana Muffin)]]

***

### regplot
**Purpose:** Generating regression plot using [Seaborn](https://seaborn.pydata.org/) 

**Commands:** 
* ```plot regplot {dataframe|df|frame|table} <variable name> x=<column name> y=<column name>```
* ```plot regplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name>```
* ```plot regplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name> order=<int> scatter=<bool> color=<color> ...```

**Examples:**
* Using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,4,5,4,5
let df be dataframe x:x y:y
plot regplot dataframe df x=x y=y
plot regplot dataframe df x=x y=y order=2
```
* Using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,4,5,4,5
let df be dataframe x:x y:y
plot regplot dataframe data=df x=x y=y
plot regplot dataframe data=df x=x y=y order=2 scatter=true
```

**Implementation:**  Since [[Release 0.9.0 (Chocolate Banana Muffin)]]

***

***

### scatterplot
**Purpose:** Generating scatter plot using [Seaborn](https://seaborn.pydata.org/) 

**Commands:** 
* ```plot scatterplot {dataframe|df|frame|table} <variable name> x=<column name> y=<column name>```
* ```plot scatterplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name>```
* ```plot scatterplot {dataframe|df|frame|table} data=<variable name> x=<column name> y=<column name> hue=<column name> size=<column name> palette=<palette name> ...```

**Examples:**
* Using non-keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,4,6,8,10
let df be dataframe x:x y:y
plot scatterplot dataframe df x=x y=y
```
* Using keyword arguments
```
let x be list 1,2,3,4,5
let y be list 2,4,6,8,10
let df be dataframe x:x y:y
plot scatterplot dataframe data=df x=x y=y
```

**Implementation:**  Since [[Release 0.9.0 (Chocolate Banana Muffin)]]

***

