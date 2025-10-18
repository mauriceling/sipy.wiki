**Overarching purpose:** Performs survival analyses on the data set.

The following are implemented:
1. [Accelerated Failure Time Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#accelerated-failure-time-model-using-r)
1. [Competing-Risks Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#competing-risks-model-using-r)
1. [Cox-Interaction Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#cox-interaction-model-using-r)
1. [Cox Proportional Hazard (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#cox-proportional-hazard-using-r)
1. [Exponential Accelerated Failure Time Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#exponential-accelerated-failure-time-model-using-r)
1. [Frailty-Cox Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#frailty-cox-model-using-r)
1. [Interval-Censored Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#interval-censored-model-using-r)
1. [Kaplan-Meier (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#kaplan-meier-using-r)
1. [Left-Truncated Cox Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#left-truncated-cox-model-using-r)
1. [Log-rank (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survivallog-rank-using-r)
1. [Nonparametric Interval-Censored Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#nonparametric-interval-censored-model-using-r)
1. [Parametric AFT Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#parametric-aft-model-using-r)
1. [Parametric Interval-Censored Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#parametric-interval-censored-model-using-r)
1. [Semiparametric Interval-Censored Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#semiparametric-interval-censored-model-using-r)
1. [Time-Dependent Cox Model (Using R)](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival#time-dependent-cox-model-using-r)

***

### Kaplan-Meier (Using R)
**Purpose:** Performs Non-parametric Kaplan-Meier estimator analysis

**Commands:** 
* ```rsurvival {km|kaplan|kaplan-meier} data=<dataframe> time=<time> event=<event> group=<group>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival km data=df time=time event=event group=group
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival km data=surdata time=time_months event=status group=arm
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Log-rank (Using R)
**Purpose:** Performs Log-rank test analysis for group differences

**Commands:** 
* ```rsurvival {logrank|log-rank} data=<dataframe> time=<time> event=<event> group=<group>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival logrank data=df time=time event=event group=group
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival logrank data=surdata time=time_months event=status group=arm
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Cox Proportional Hazard (Using R)
**Purpose:** Performs Cox Proportional Hazard analysis

**Commands:** 
* ```rsurvival {cox|coxph} data=<dataframe> time=<time> event=<event> covariates=<cov1,cov2,...>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival cox data=df time=time event=event covariates=age,sex
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival cox data=surdata time=time_months event=status covariates=age,sex,stage
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Accelerated Failure Time Model (Using R)
**Purpose:** Performs Parametric accelerated failure time model (Weibull) analysis

**Commands:** 
* ```rsurvival aft data=<dataframe> time=<time> event=<event> covariates=<cov1,cov2,...>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival aft data=df time=time event=event covariates=group,age,sex dist=weibull
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival aft data=surdata time=time_months event=status covariates=arm,age,sex,stage,biomarker_baseline,qol_baseline dist=weibull
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Interval-Censored Model (Using R)
**Purpose:** Performs Parametric survival model for intervals model analysis

**Commands:** 
* ```rsurvival {intcens|interval-censored} data=<dataframe> time1=<time1> time2=<time2> event=<event> [group=<group>]```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival intcens data=df time1=time1 time2=time2 event=event group=group
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Left-Truncated Cox Model (Using R)
**Purpose:** Performs Cox PH with left-truncated data model analysis

**Commands:** 
* ```rsurvival {ltcox|left-truncated-cox} data=<dataframe> entry=<entry> time=<time> event=<event> covariates=<cov1,cov2,...>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival ltcox data=df entry=entry time=time event=event covariates=group,age,sex
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Exponential Accelerated Failure Time Model (Using R)
**Purpose:** Performs AFT with exponential distribution model analysis

**Commands:** 
* ```rsurvival {expaft|exponential-aft} data=<dataframe> time=<time> event=<event> covariates=<cov1,cov2,...>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival expaft data=df time=time event=event covariates=group,age,sex
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival expaft data=surdata time=time_months event=status covariates=arm,age,sex,stage
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Cox-Interaction Model (Using R)
**Purpose:** Performs Cox PH model with interaction model (e.g., group * age) analysis

**Commands:** 
* ```rsurvival {coxint|cox-interaction} data=<dataframe> time=<time> event=<event> covariates=<cov1:cov2,...>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival coxint data=df time=time event=event covariates=age,sex, group:age,group:sex
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival coxint data=surdata time=time_months event=status covariates=age,sex,stage, arm:age
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Frailty-Cox Model (Using R)
**Purpose:** Performs Cox proportional hazard model with frailty term analysis

**Commands:** 
* ```rsurvival {frailtycox|frailty-cox} data=<dataframe> time=<time> event=<event> group=<frailty_group> covariates=<cov1,cov2,...>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival frailtycox data=df time=time event=event group=group covariates=age,sex
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival frailtycox data=surdata time=time_months event=status group=center covariates=age,sex,stage
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Time-Dependent Cox Model (Using R)
**Purpose:** Performs Cox model with time-dependent covariates analysis

**Commands:** 
* ```rsurvival {tdcox|time-dependent-cox} data=<dataframe> time=<time> event=<event> covariates=<timevarying,...>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival tdcox data=df time=time event=event group=group covariates=age,sex
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival tdcox data=surdata time=time_months event=status group=arm covariates=treatment_td,age,sex
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Competing-Risks Model (Using R)
**Purpose:** Performs Fine-Gray competing risks regression model analysis

**Commands:** 
* ```rsurvival {competing|competing-risks} data=<dataframe> time=<time> event=<event> cause=<cause> [covariates=<...>] [group=<group>]```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival competing data=df time=time event=event cause=event group=group covariates=age,sex
```
* From file
```
read excel surdata from data/survival_dataset.xlsx data
rsurvival competing data=surdata time=time_months event=status cause=cause group=arm covariates=age,sex
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Nonparametric Interval-Censored Model (Using R)
**Purpose:** Performs Nonparametric Interval-Censored model (NPMLE) analysis

**Commands:** 
* ```rsurvival {intnp|interval-np} data=<dataframe> time1=<time1> time2=<time2> event=<event> group=<group>```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival intnp data=df time1=time1 time2=time2 event=event group=group
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Parametric Interval-Censored Model (Using R)
**Purpose:** Performs Parametric Interval-Censored Model (Weibull) analysis

**Commands:** 
* ```rsurvival {intpar|interval-par} data=<dataframe> time1=<time1> time2=<time2> event=<event> covariates=<...> [dist=<weibull>]```

**Examples:**
* From data frame
```
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival intpar data=df time1=time1 time2=time2 event=event covariates=group,age,sex dist=weibull
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Semiparametric Interval-Censored Model (Using R)
**Purpose:** Performs Semiparametric Interval-Censored Model analysis

**Commands:** 
* ```rsurvival {intsp|interval-sp} data=<dataframe> time1=<time1> time2=<time2> event=<event> covariates=<...>```

**Examples:**
* From data frame
```
Example:
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival intsp data=df time1=time1 time2=time2 event=event covariates=group,age,sex
```

**Implementation:** [[Release 0.7.0 (Keropok)]]

***

### Parametric AFT Model (Using R)
**Purpose:** Performs Parametric AFT (log-logistic dist.) Model analysis

**Commands:** 
* ```rsurvival {int-aft|interval-aft} data=<dataframe> time1=<time1> time2=<time2> event=<event> covariates=<...>```

**Examples:**
* From data frame
```
Example:
let entry be clist 0,1,2,0,3,1,2,0,4,1
let time be clist 5,6,6,2,4,3,10,12,8,9
let time1 be clist 1,2,2,0,4,3,5,0,6,5
let time2 be clist 3,4,4,2,5,5,6,2,7,6
let event be dlist 1,1,0,1,1,0,1,0,1,1
let group be slist A,A,A,B,B,B,A,B,B,A
let age be clist 30,45,38,50,60,41,33,55,48,36
let sex be slist M,F,M,F,F,M,M,F,M,F
let df be dataframe entry:entry time:time time1:time1 time2:time2 event:event group:group age:age sex:sex
rsurvival int-aft data=df time1=time1 time2=time2 event=event covariates=group,age,sex
```

**Implementation:** [[Release 0.7.0 (Keropok)]]
