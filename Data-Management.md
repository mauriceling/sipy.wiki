**Overarching purpose:** Commands to assign / import / manipulate / export data in and out of SiPy.

The following commands are implemented:
1. [let: be: frame](https://github.com/mauriceling/sipy/wiki/Data-Management#let-be-frame)
1. [let: be: list](https://github.com/mauriceling/sipy/wiki/Data-Management#let-be-list)
1. [let: be: dlist](https://github.com/mauriceling/sipy/wiki/Data-Management#let-be-dlist)
1. [let: be: slist](https://github.com/mauriceling/sipy/wiki/Data-Management#let-be-slist)
1. [let: be: number](https://github.com/mauriceling/sipy/wiki/Data-Management#let-be-number)
1. [let: csv](https://github.com/mauriceling/sipy/wiki/Data-Management#let-csv)
1. [let: from: frame](https://github.com/mauriceling/sipy/wiki/Data-Management#let-from-frame)
1. [let: melt](https://github.com/mauriceling/sipy/wiki/Data-Management#let-melt)
1. [let: merge](https://github.com/mauriceling/sipy/wiki/Data-Management#let-merge)
1. [let: pivot](https://github.com/mauriceling/sipy/wiki/Data-Management#let-pivot)
1. [read: csv](https://github.com/mauriceling/sipy/wiki/Data-Management#read-csv)
1. [read: excel](https://github.com/mauriceling/sipy/wiki/Data-Management#read-excel)

***

### let: be: frame
**Purpose:** Assembling a data frame / table variable from existing list data.

**Commands:** ```let <variable name> be {dataframe|df|frame|table} <data descriptor>```

**Implementation:** Since [[Release 0.1.0 (Giant Turtle)]]

**Example:** `x = [1, 2, 3, 4, 5]`, `y = [2, 3, 4, 5, 6]`, and z is made up of x and y
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
```
***

### let: be: list
**Purpose:** Assigning variable name to a continuous (float) list / array.

**Commands:** ```let <variable_name> be {list|clist|series|tuple|vector} <comma-separated values>```

**Implementation:** Since [[Release 0.1.0 (Giant Turtle)]]

**Example:** `x = [1, 2, 3, 4, 5]`
```
let x be list 1,2,3,4,5
```
***

### let: be: dlist
**Purpose:** Assigning variable name to a discrete (integer) list / array.

**Commands:** ```let <variable_name> be dlist <comma-separated values>```

**Implementation:** Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

**Example:** `x = [1, 2, 3, 4, 5]`
```
let x be dlist 1,2,3,4,5
```
***

### let: be: slist
**Purpose:** Assigning variable name to a string (character) list / array.

**Commands:** ```let <variable_name> be slist <comma-separated values>```

**Implementation:** Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]]

**Example:** `x = ["A", "B", "C", "D", "E"]`
```
let x be dlist A,B,C,D,E
```
***

### let: be: number
**Purpose:** Assigning variable name to a number.

**Commands:** ```let <variable_name> be {numeric|number|num|integer|int|float|value} <value>```

**Example:** `x = 2`
```
let x be number 2
```

**Implementation:** Since [[Release 0.1.0 (Giant Turtle)]]

***

### let: csv
**Purpose:** Save a dataframe into a CSV file.

**Commands:** ```let <variable_name> csv <file name>```

**Example:**
```
let yN be clist 1.2, 2.3, 3.1, 4.8, 5.6, 6.2, 7.9, 8.4, 9.7, 10.5
let yB be dlist 1, 0, 1, 0, 1, 0, 1, 1, 0, 1
let yC be slist A, B, C, A, B, C, A, B, C, A
let x1 be clist 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
let x2 be clist 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
let x3 be clist 5, 8, 6, 10, 12, 14, 18, 20, 24, 30
let x4 be clist 3.1, 5.2, 2.7, 8.6, 9.1, 4.4, 7.8, 6.5, 10.2, 11.3
let x5 be clist 100, 90, 80, 70, 60, 50, 40, 30, 20, 10
let df be dataframe yN:yN yB:yB x1:x1 x2:x2 x3:x3 x4:x4 x5:x5
let df csv dummyData.csv
```

**Implementation:** Since [[[Release 0.8.0 (Mango Yoghurt Cake)]]

***

### let: from: frame
**Purpose:** Extract a column from data frame as list.

**Commands:** ```let <new_variable_name> from {dataframe|df|frame|table} <existing_variable_name> <series name>```

**Example:** 
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe x:x y:y
let k from dataframe z x
```

**Implementation:** Since [[Release 0.3.0 (Durian)]]

***

### let: melt
**Purpose:** Convert a data frame from wide format to long format (opposite of pivot).

**Commands:** ```let <new_variable_name> melt <existing_variable_name> factor_name=<name of new factor> value_name=<name of value>```

**Example:**
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe X:x Y:y
let m melt z factor_name=factor value_name=value
```

**Implementation:** Since [[Release 0.5.0 (Watermelon)]]

***

### let: merge
**Purpose:** Join 2 data frames by matching columns (similar to SQL joins)

**Commands:** ```let <new_variable_name> merge <existing_variable_name A> <existing_variable_name B> on=<column to merge on> how=<type of merge>```

**Example:**
```
let key be slist A,B,C,D,E
let x1 be list 1,2,3,4,5
let x2 be list 2,3,4,5,6
let d1 be dataframe K:key X1:x1 X2:x2
let y be list 3,4,5,6,7
let d2 be dataframe K:key Y:y
let m1 merge d1 d2 on=K how=inner
let m2 merge d1 d2 how=cross
```

**Implementation:** Since [[Release 0.7.0 (Keropok)]]


***

### let: pivot
**Purpose:** Convert a data frame from long format to wide format (opposite of melt).

**Commands:** ```let <new_variable_name> pivot <existing_variable_name> columns=<column to pivot> values=<values column>```

**Example:**
```
let x be list 1,2,3,4,5
let y be list 2,3,4,5,6
let z be dataframe X:x Y:y
let m melt z factor_name=factor value_name=value
let w pivot m columns=factor values=value
```

**Implementation:** Since [[Release 0.7.0 (Keropok)]]

***

### read: csv
**Purpose:** Read data from CSV data source.

**Commands:** 
1. ```read csv <variable_name> from <file_name>```
1. ```read csv <variable_name> from <URL>```

**Example:** Import random_5_samples.csv in ./data folder as random_5_csv variable
```
read csv random_5_csv from data/random_5_samples.csv
```
**Example:** Import CSV from a URL
```
read csv europop from https://raw.githubusercontent.com/softhints/Pandas-Exercises-Projects/refs/heads/main/data/europe_pop.csv
```
 
**Implementation:** Since [[Release 0.7.0 (Keropok)]]

***

### read: excel
**Purpose:** Read data from Microsoft Excel workbook.

**Commands:** ```read excel <variable_name> from <file_name> <sheet_name>```

**Example:** Import Sheet1 of random_5_samples.xlsx in ./data folder as edata variable
```
read excel edata from data/random_5_samples.xlsx Sheet1
```
 
**Implementation:** Since [[Release 0.1.0 (Giant Turtle)]]