**Overarching purpose:** Calculate the mean of a given data set.

The following means are implemented:
1. [Arithmetic Mean](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Mean#arithmetic-mean)
2. [Geometric Mean](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Mean#geometric-mean)
3. [Harmonic Mean](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Mean#harmonic-mean)

***

### Arithmetic Mean
**Purpose:** Calculate the arithmetic mean (also known as average) of a given data set.

**Command:** 
* ```mean {arithmetic|amean|average|avg|mean} <variable_name>```
* ```mean {arithmetic|amean|average|avg|mean} data=<variable_name>```

**Example:**
```
let x be list 2,3,4,5,6,7,8,9
mean arithmetic x
mean arithmetic data=x
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument
***

### Geometric Mean
**Purpose:** Calculate the geometric mean of a given data set.

**Command:** 
* ```mean {geometric|gmean|geo} <variable_name>```
* ```mean {geometric|gmean|geo} data=<variable_name>```

**Example:**
```
let x be list 2,3,4,5,6,7,8,9
mean geometric x
mean geometric data=x
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument
***

### Harmonic Mean
**Purpose:** Calculate the harmonic mean of a given data set.

**Command:** 
* ```mean {harmonic|hmean|harm} <variable_name>```
* ```mean {harmonic|hmean|harm} data=<variable_name>```

**Example:**
```
let x be list 2,3,4,5,6,7,8,9
mean harmonic x
mean harmonic data=x
```

**Implementation:** 
* Since [[Release 0.1.0 (Giant Turtle)]]
* Since [[Release 0.6.0 (Otoro-Chutoro Continuum)]] for keyword argument