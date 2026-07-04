---
title:  |
  | \vspace{5cm} \huge  Mobile price classification
subtitle: | 
  | \Large Statistical learning with deep artificial neural networks
author:
- Inés Combalia
date: "April 2024"
output:
  html_document:
    code_folding: show
    highlight: haddock
    keep_md: yes
    number_sections: yes
    theme: readable
    toc: yes
    toc_float:
      collapsed: no
      smooth_scroll: yes
      toc_depth: 3
  pdf_document: 
    fig_caption: yes
    number_sections: true
    fig_width: 6
    fig_height: 4.5
header-includes:
- \pagenumbering{gobble}
- \usepackage{subfig, float}
- \usepackage[labelsep=period]{caption}
- \usepackage[labelfont=bf]{caption}
- \renewcommand{\and}{\\}
---

\newpage

\tableofcontents

\pagebreak

\pagenumbering{arabic}



# Introduction

In this task, we aim to predict mobile price ranges using Deep Neural Networks (DNN). The dataset provided contains various features that describe mobile phone specifications, ranging from battery power and camera quality to connectivity options such as Bluetooth and Wi-Fi. The response variable, 'price_range', categorizes mobile phones into four distinct classes: 0 for low cost, 1 for medium cost, 2 for high cost, and 3 for very high cost.

\pagebreak

# Descriptive analysis

The dataset provided contains values corresponding to mobile phone specifications. Below are the variables included in our analysis:

<table class=" lightable-paper table" style='font-family: "Arial Narrow", arial, helvetica, sans-serif; width: auto !important; margin-left: auto; margin-right: auto; margin-left: auto; margin-right: auto;'>
 <thead>
  <tr>
   <th style="text-align:left;"> Variable </th>
   <th style="text-align:left;"> Description </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> battery_power </td>
   <td style="text-align:left;width: 40em; "> Total energy a battery can store in one time measured in mAh </td>
  </tr>
  <tr>
   <td style="text-align:left;"> blue </td>
   <td style="text-align:left;width: 40em; "> Has Bluetooth or not </td>
  </tr>
  <tr>
   <td style="text-align:left;"> clock_speed </td>
   <td style="text-align:left;width: 40em; "> Speed at which the microprocessor executes instructions </td>
  </tr>
  <tr>
   <td style="text-align:left;"> dual_sim </td>
   <td style="text-align:left;width: 40em; "> Has dual SIM support or not </td>
  </tr>
  <tr>
   <td style="text-align:left;"> fc </td>
   <td style="text-align:left;width: 40em; "> Front Camera megapixels </td>
  </tr>
  <tr>
   <td style="text-align:left;"> four_g </td>
   <td style="text-align:left;width: 40em; "> Has 4G or not </td>
  </tr>
  <tr>
   <td style="text-align:left;"> int_memory </td>
   <td style="text-align:left;width: 40em; "> Internal Memory in Gigabytes </td>
  </tr>
  <tr>
   <td style="text-align:left;"> m_dep </td>
   <td style="text-align:left;width: 40em; "> Mobile Depth in cm </td>
  </tr>
  <tr>
   <td style="text-align:left;"> mobile_wt </td>
   <td style="text-align:left;width: 40em; "> Weight of the mobile phone </td>
  </tr>
  <tr>
   <td style="text-align:left;"> n_cores </td>
   <td style="text-align:left;width: 40em; "> Number of cores of the processor </td>
  </tr>
  <tr>
   <td style="text-align:left;"> pc </td>
   <td style="text-align:left;width: 40em; "> Primary Camera megapixels </td>
  </tr>
  <tr>
   <td style="text-align:left;"> px_height </td>
   <td style="text-align:left;width: 40em; "> Pixel Resolution Height </td>
  </tr>
  <tr>
   <td style="text-align:left;"> px_width </td>
   <td style="text-align:left;width: 40em; "> Pixel Resolution Width </td>
  </tr>
  <tr>
   <td style="text-align:left;"> ram </td>
   <td style="text-align:left;width: 40em; "> Random Access Memory in Megabytes </td>
  </tr>
  <tr>
   <td style="text-align:left;"> sc_h </td>
   <td style="text-align:left;width: 40em; "> Screen Height of mobile in cm </td>
  </tr>
  <tr>
   <td style="text-align:left;"> sc_w </td>
   <td style="text-align:left;width: 40em; "> Screen Width of mobile in cm </td>
  </tr>
  <tr>
   <td style="text-align:left;"> talk_time </td>
   <td style="text-align:left;width: 40em; "> Longest time that a single battery charge will last when you are </td>
  </tr>
  <tr>
   <td style="text-align:left;"> three_g </td>
   <td style="text-align:left;width: 40em; "> Has 3G or not </td>
  </tr>
  <tr>
   <td style="text-align:left;"> touch_screen </td>
   <td style="text-align:left;width: 40em; "> Has a touch screen or not </td>
  </tr>
  <tr>
   <td style="text-align:left;"> wifi </td>
   <td style="text-align:left;width: 40em; "> Has Wi-Fi or not </td>
  </tr>
  <tr>
   <td style="text-align:left;"> price_range </td>
   <td style="text-align:left;width: 40em; "> Response variable, with value of 0 (low cost), 1 (medium cost), 2 (high cost), and 3 (very high cost) </td>
  </tr>
</tbody>
</table>


```r
mobile <-read.csv("mobile.csv",header=T, sep=";",encoding = "latin1") 
```

A quick exploration can be done wirh the `swirl` package:


```r
library(skimr)
skim(mobile)
```


Table: Data summary

|                         |       |
|:------------------------|:------|
|Name                     |mobile |
|Number of rows           |2000   |
|Number of columns        |21     |
|_______________________  |       |
|Column type frequency:   |       |
|numeric                  |21     |
|________________________ |       |
|Group variables          |None   |


**Variable type: numeric**

|skim_variable | n_missing| complete_rate|    mean|      sd|    p0|     p25|    p50|     p75| p100|hist  |
|:-------------|---------:|-------------:|-------:|-------:|-----:|-------:|------:|-------:|----:|:-----|
|battery_power |         0|             1| 1238.52|  439.42| 501.0|  851.75| 1226.0| 1615.25| 1998|▇▇▇▇▇ |
|blue          |         0|             1|    0.50|    0.50|   0.0|    0.00|    0.0|    1.00|    1|▇▁▁▁▇ |
|clock_speed   |         0|             1|    1.52|    0.82|   0.5|    0.70|    1.5|    2.20|    3|▇▃▃▃▃ |
|dual_sim      |         0|             1|    0.51|    0.50|   0.0|    0.00|    1.0|    1.00|    1|▇▁▁▁▇ |
|fc            |         0|             1|    4.31|    4.34|   0.0|    1.00|    3.0|    7.00|   19|▇▃▂▁▁ |
|four_g        |         0|             1|    0.52|    0.50|   0.0|    0.00|    1.0|    1.00|    1|▇▁▁▁▇ |
|int_memory    |         0|             1|   32.05|   18.15|   2.0|   16.00|   32.0|   48.00|   64|▇▆▇▇▇ |
|m_dep         |         0|             1|    0.50|    0.29|   0.1|    0.20|    0.5|    0.80|    1|▇▆▆▆▅ |
|mobile_wt     |         0|             1|  140.25|   35.40|  80.0|  109.00|  141.0|  170.00|  200|▇▇▇▇▇ |
|n_cores       |         0|             1|    4.52|    2.29|   1.0|    3.00|    4.0|    7.00|    8|▇▃▇▃▇ |
|pc            |         0|             1|    9.92|    6.06|   0.0|    5.00|   10.0|   15.00|   20|▇▆▆▆▆ |
|px_height     |         0|             1|  645.11|  443.78|   0.0|  282.75|  564.0|  947.25| 1960|▇▇▅▂▁ |
|px_width      |         0|             1| 1251.52|  432.20| 500.0|  874.75| 1247.0| 1633.00| 1998|▇▇▇▇▇ |
|ram           |         0|             1| 2124.21| 1084.73| 256.0| 1207.50| 2146.5| 3064.50| 3998|▇▇▇▇▇ |
|sc_h          |         0|             1|   12.31|    4.21|   5.0|    9.00|   12.0|   16.00|   19|▆▇▇▇▇ |
|sc_w          |         0|             1|    5.77|    4.36|   0.0|    2.00|    5.0|    9.00|   18|▇▆▃▂▁ |
|talk_time     |         0|             1|   11.01|    5.46|   2.0|    6.00|   11.0|   16.00|   20|▇▇▆▇▇ |
|three_g       |         0|             1|    0.76|    0.43|   0.0|    1.00|    1.0|    1.00|    1|▂▁▁▁▇ |
|touch_screen  |         0|             1|    0.50|    0.50|   0.0|    0.00|    1.0|    1.00|    1|▇▁▁▁▇ |
|wifi          |         0|             1|    0.51|    0.50|   0.0|    0.00|    1.0|    1.00|    1|▇▁▁▁▇ |
|price_range   |         0|             1|    1.50|    1.12|   0.0|    0.75|    1.5|    2.25|    3|▇▇▁▇▇ |

```r
str(mobile)
```

```
## 'data.frame':	2000 obs. of  21 variables:
##  $ battery_power: int  842 1021 563 615 1821 1859 1821 1954 1445 509 ...
##  $ blue         : int  0 1 1 1 1 0 0 0 1 1 ...
##  $ clock_speed  : num  2.2 0.5 0.5 2.5 1.2 0.5 1.7 0.5 0.5 0.6 ...
##  $ dual_sim     : int  0 1 1 0 0 1 0 1 0 1 ...
##  $ fc           : int  1 0 2 0 13 3 4 0 0 2 ...
##  $ four_g       : int  0 1 1 0 1 0 1 0 0 1 ...
##  $ int_memory   : int  7 53 41 10 44 22 10 24 53 9 ...
##  $ m_dep        : num  0.6 0.7 0.9 0.8 0.6 0.7 0.8 0.8 0.7 0.1 ...
##  $ mobile_wt    : int  188 136 145 131 141 164 139 187 174 93 ...
##  $ n_cores      : int  2 3 5 6 2 1 8 4 7 5 ...
##  $ pc           : int  2 6 6 9 14 7 10 0 14 15 ...
##  $ px_height    : int  20 905 1263 1216 1208 1004 381 512 386 1137 ...
##  $ px_width     : int  756 1988 1716 1786 1212 1654 1018 1149 836 1224 ...
##  $ ram          : int  2549 2631 2603 2769 1411 1067 3220 700 1099 513 ...
##  $ sc_h         : int  9 17 11 16 8 17 13 16 17 19 ...
##  $ sc_w         : int  7 3 2 8 2 1 8 3 1 10 ...
##  $ talk_time    : int  19 7 9 11 15 10 18 5 20 12 ...
##  $ three_g      : int  0 1 1 1 1 1 1 1 1 1 ...
##  $ touch_screen : int  0 1 1 0 1 0 0 1 0 0 ...
##  $ wifi         : int  1 0 0 0 0 0 1 1 0 0 ...
##  $ price_range  : int  1 2 2 2 1 1 3 0 0 0 ...
```

```r
table(mobile$price_range)
```

```
## 
##   0   1   2   3 
## 500 500 500 500
```

There is a total of 2000 observations collected from mobile phones. It is a dataset with no missing values.
We observe varying values across the minimum and maximum range for some variables. Therefore, it will be necessary to perform a transformation to normalize the numerical data.
Among the 20 explanatory variables, 6 are binary, providing information on features such as Bluetooth connectivity, dual SIM support, 4G compatibility, 3G connectivity, touch screen functionality, and Wi-Fi availability.


```r
numerical_column_names <- c('battery_power', 'clock_speed', 'fc', 'int_memory', 'm_dep', 'mobile_wt', 'n_cores', 'pc', 'px_height', 'px_width', 'ram', 'sc_h', 'sc_w', 'talk_time')

# Define categorical column names
categorical_column_names <- c('blue', 'dual_sim', 'four_g', 'three_g', 'touch_screen', 'wifi')

# Subset the dataframe Df to select only the numerical columns
numerical_columns <- mobile[, numerical_column_names, drop = FALSE]

# Subset the dataframe Df to select only the categorical columns
categorical_columns <- mobile[, categorical_column_names, drop = FALSE]

# Convert the dataframes to lists
numerical_columns <- lapply(numerical_columns, as.list)
categorical_columns <- lapply(categorical_columns, as.list)
```


```r
# Define the categorical and continuous features
cat_features <- colnames(mobile)[sapply(mobile, function(x) length(unique(x))) < 25]
cont_features <- colnames(mobile)[sapply(mobile, function(x) length(unique(x))) >= 25]

# Get the number of categorical and continuous features
num_cat_features <- length(cat_features)
num_cont_features <- length(cont_features)

# Print the total number of features except for the target
print(paste("Total number of features except for the target:", length(colnames(mobile)) - 1))
```

```
## [1] "Total number of features except for the target: 20"
```

```r
# Print the number of categorical and continuous features
print(paste("Number of categorical (<25 Unique Values) features:", num_cat_features))
```

```
## [1] "Number of categorical (<25 Unique Values) features: 14"
```

```r
print(paste("Number of continuous features:", num_cont_features))
```

```
## [1] "Number of continuous features: 7"
```

```r
# Create a dataframe for the pie chart
pie_df <- data.frame(
  Features = c("Categorical (<25 Unique Values)", "Continuous"),
  Count = c(num_cat_features, num_cont_features)
)

# Create the pie chart using ggplot2
pie_chart <- ggplot(pie_df, aes(x = "", y = Count, fill = Features)) +
  geom_bar(stat = "identity", width = 1, color = "white") +
  coord_polar("y", start = 0) +
  theme_void() +
  theme(legend.position = "right") +
  scale_fill_manual(values = c("#bbddcb", "#cdddbb")) +  # Set colors
  labs(title = "Distribution of Categorical and Continuous Features") +
  theme(plot.title = element_text(size = 16))

# Show the pie chart
print(pie_chart)
```

![](Task1_files/figure-html/unnamed-chunk-4-1.png)<!-- -->


```r
heatmap(as.matrix(mobile))
```

![](Task1_files/figure-html/unnamed-chunk-5-1.png)<!-- -->

```r
pca <- prcomp(mobile[,-21], scale = TRUE)
summary(pca)
```

```
## Importance of components:
##                            PC1     PC2     PC3     PC4     PC5     PC6     PC7
## Standard deviation     1.29509 1.27377 1.25800 1.19543 1.05901 1.04266 1.03230
## Proportion of Variance 0.08386 0.08112 0.07913 0.07145 0.05608 0.05436 0.05328
## Cumulative Proportion  0.08386 0.16499 0.24412 0.31557 0.37164 0.42600 0.47928
##                            PC8     PC9    PC10    PC11    PC12    PC13    PC14
## Standard deviation     1.01016 1.00848 1.00284 0.99031 0.98734 0.97583 0.97553
## Proportion of Variance 0.05102 0.05085 0.05028 0.04904 0.04874 0.04761 0.04758
## Cumulative Proportion  0.53030 0.58116 0.63144 0.68048 0.72922 0.77683 0.82441
##                           PC15    PC16    PC17    PC18    PC19    PC20
## Standard deviation     0.94807 0.93601 0.70768 0.68724 0.64252 0.59233
## Proportion of Variance 0.04494 0.04381 0.02504 0.02361 0.02064 0.01754
## Cumulative Proportion  0.86935 0.91316 0.93820 0.96182 0.98246 1.00000
```

```r
plot(pca,type = "l")
```

![](Task1_files/figure-html/unnamed-chunk-5-2.png)<!-- -->

```r
corrgram::corrgram(mobile)
```

![](Task1_files/figure-html/unnamed-chunk-5-3.png)<!-- -->

With PCA, the heatmap, and the correlogram, it is clearly demonstrated that the explanatory variables contributing the most information for classifying mobile phone prices are, firstly, the RAM variable, followed by the phone screen dimensions (px_height, px_width), and battery power. These variables are again found to be significant using the compareGroups analysis.


```r
mobile[categorical_column_names] <- lapply(mobile[categorical_column_names], as.factor)
descrTable(price_range ~ . ,mobile)
```

```
## 
## --------Summary descriptives table by 'price_range'---------
## 
## _______________________________________________________________________ 
##                    0           1           2           3      p.overall 
##                  N=500       N=500       N=500       N=500              
## ¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯ 
## battery_power 1117 (411)  1229 (439)  1228 (453)  1380 (415)   <0.001   
## blue:                                                           0.698   
##     0         257 (51.4%) 255 (51.0%) 257 (51.4%) 241 (48.2%)           
##     1         243 (48.6%) 245 (49.0%) 243 (48.6%) 259 (51.8%)           
## clock_speed   1.55 (0.85) 1.49 (0.81) 1.53 (0.80) 1.52 (0.80)   0.687   
## dual_sim:                                                       0.732   
##     0         250 (50.0%) 245 (49.0%) 251 (50.2%) 235 (47.0%)           
##     1         250 (50.0%) 255 (51.0%) 249 (49.8%) 265 (53.0%)           
## fc            4.08 (4.18) 4.34 (4.50) 4.50 (4.35) 4.32 (4.33)   0.510   
## four_g:                                                         0.365   
##     0         241 (48.2%) 238 (47.6%) 253 (50.6%) 225 (45.0%)           
##     1         259 (51.8%) 262 (52.4%) 247 (49.4%) 275 (55.0%)           
## int_memory    31.2 (18.1) 32.1 (18.0) 30.9 (18.4) 34.0 (17.9)   0.033   
## m_dep         0.49 (0.29) 0.52 (0.29) 0.49 (0.29) 0.50 (0.29)   0.212   
## mobile_wt     141 (36.4)  141 (35.7)  144 (34.3)  136 (34.9)    0.013   
## n_cores       4.60 (2.27) 4.30 (2.31) 4.68 (2.26) 4.50 (2.30)   0.049   
## pc            9.57 (6.10) 9.92 (6.12) 10.0 (5.95) 10.2 (6.09)   0.480   
## px_height      536 (373)   667 (441)   632 (446)   745 (484)   <0.001   
## px_width      1150 (413)  1252 (434)  1234 (428)  1370 (427)   <0.001   
## ram            785 (363)  1679 (466)  2583 (496)  3449 (393)    0.000   
## sc_h          12.3 (4.21) 12.2 (4.23) 12.0 (4.23) 12.7 (4.17)   0.083   
## sc_w          5.68 (4.17) 5.54 (4.24) 5.71 (4.27) 6.13 (4.72)   0.171   
## talk_time     10.6 (5.40) 11.4 (5.57) 11.0 (5.43) 11.1 (5.44)   0.181   
## three_g:                                                        0.712   
##     0         127 (25.4%) 122 (24.4%) 113 (22.6%) 115 (23.0%)           
##     1         373 (74.6%) 378 (75.6%) 387 (77.4%) 385 (77.0%)           
## touch_screen:                                                   0.275   
##     0         238 (47.6%) 239 (47.8%) 265 (53.0%) 252 (50.4%)           
##     1         262 (52.4%) 261 (52.2%) 235 (47.0%) 248 (49.6%)           
## wifi:                                                           0.836   
##     0         252 (50.4%) 248 (49.6%) 248 (49.6%) 238 (47.6%)           
##     1         248 (49.6%) 252 (50.4%) 252 (50.4%) 262 (52.4%)           
## ¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯
```

When examining the distributions of all variables across the response groups, we observe fairly similar distributions across price groups, except for the variable 'ram'.


```r
res<-compareGroups(price_range ~ . , method = c(triglyc=2), data=mobile)
plot(res, bivar=TRUE, type="png")
```

![](Task1_files/figure-html/unnamed-chunk-7-1.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-2.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-3.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-4.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-5.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-6.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-7.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-8.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-9.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-10.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-11.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-12.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-13.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-14.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-15.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-16.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-17.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-18.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-19.png)<!-- -->![](Task1_files/figure-html/unnamed-chunk-7-20.png)<!-- -->
\pagebreak

# Train test set

Split the data into two sets: training and testing data. We chose 67% of the data for training and 33% for testing. Additionally, we selected a seed value of 123 to ensure reproducibility of the same sample sequence for training and testing.

Firstly, we will scale the numerical variables and conduct a quick exploration of the normalized data. Additionally, we will transform the dependent variable using one-hot encoding, a process that converts integer classes into binary values. Both the independent and dependent variables will be formatted as arrays to be compatible with TensorFlow.


```r
mobile$n_cores <- as.numeric(mobile$n_cores)
mobile[numerical_column_names] <-scale(mobile[numerical_column_names])
skim(mobile)
```


Table: Data summary

|                         |       |
|:------------------------|:------|
|Name                     |mobile |
|Number of rows           |2000   |
|Number of columns        |21     |
|_______________________  |       |
|Column type frequency:   |       |
|factor                   |6      |
|numeric                  |15     |
|________________________ |       |
|Group variables          |None   |


**Variable type: factor**

|skim_variable | n_missing| complete_rate|ordered | n_unique|top_counts      |
|:-------------|---------:|-------------:|:-------|--------:|:---------------|
|blue          |         0|             1|FALSE   |        2|0: 1010, 1: 990 |
|dual_sim      |         0|             1|FALSE   |        2|1: 1019, 0: 981 |
|four_g        |         0|             1|FALSE   |        2|1: 1043, 0: 957 |
|three_g       |         0|             1|FALSE   |        2|1: 1523, 0: 477 |
|touch_screen  |         0|             1|FALSE   |        2|1: 1006, 0: 994 |
|wifi          |         0|             1|FALSE   |        2|1: 1014, 0: 986 |


**Variable type: numeric**

|skim_variable | n_missing| complete_rate| mean|   sd|    p0|   p25|   p50|  p75| p100|hist  |
|:-------------|---------:|-------------:|----:|----:|-----:|-----:|-----:|----:|----:|:-----|
|battery_power |         0|             1|  0.0| 1.00| -1.68| -0.88| -0.03| 0.86| 1.73|▇▇▇▇▇ |
|clock_speed   |         0|             1|  0.0| 1.00| -1.25| -1.01| -0.03| 0.83| 1.81|▇▃▃▃▃ |
|fc            |         0|             1|  0.0| 1.00| -0.99| -0.76| -0.30| 0.62| 3.38|▇▃▂▁▁ |
|int_memory    |         0|             1|  0.0| 1.00| -1.66| -0.88|  0.00| 0.88| 1.76|▇▆▇▇▇ |
|m_dep         |         0|             1|  0.0| 1.00| -1.39| -1.05| -0.01| 1.03| 1.73|▇▆▆▆▅ |
|mobile_wt     |         0|             1|  0.0| 1.00| -1.70| -0.88|  0.02| 0.84| 1.69|▇▇▇▇▇ |
|n_cores       |         0|             1|  0.0| 1.00| -1.54| -0.66| -0.23| 1.08| 1.52|▇▃▇▃▇ |
|pc            |         0|             1|  0.0| 1.00| -1.64| -0.81|  0.01| 0.84| 1.66|▇▆▆▆▆ |
|px_height     |         0|             1|  0.0| 1.00| -1.45| -0.82| -0.18| 0.68| 2.96|▇▇▅▂▁ |
|px_width      |         0|             1|  0.0| 1.00| -1.74| -0.87| -0.01| 0.88| 1.73|▇▇▇▇▇ |
|ram           |         0|             1|  0.0| 1.00| -1.72| -0.85|  0.02| 0.87| 1.73|▇▇▇▇▇ |
|sc_h          |         0|             1|  0.0| 1.00| -1.73| -0.78| -0.07| 0.88| 1.59|▆▇▇▇▇ |
|sc_w          |         0|             1|  0.0| 1.00| -1.32| -0.86| -0.18| 0.74| 2.81|▇▆▃▂▁ |
|talk_time     |         0|             1|  0.0| 1.00| -1.65| -0.92|  0.00| 0.91| 1.65|▇▇▆▇▇ |
|price_range   |         0|             1|  1.5| 1.12|  0.00|  0.75|  1.50| 2.25| 3.00|▇▇▁▇▇ |

```r
X <- mobile %>% 
  select(1:20) %>%  
  as.matrix() 
X <- apply(X, 2, as.numeric)


y <- mobile %>% 
  select(21) %>%    
  as.matrix()  

y <- to_categorical(y)

set.seed(123)

test_size <- round(nrow(X) * (1/3))  


indices <- sample(1:nrow(X), test_size)


X_train <- X[-indices, ]
X_test <- X[indices, ]
y_train <- y[-indices, ]
y_test <- y[indices, ]
dim(X_train)
```

```
## [1] 1333   20
```

```r
dim(X_test)
```

```
## [1] 667  20
```

```r
str(X_train)
```

```
##  num [1:1333, 1:20] -0.902 -0.495 -1.537 -1.419 1.326 ...
##  - attr(*, "dimnames")=List of 2
##   ..$ : NULL
##   ..$ : chr [1:20] "battery_power" "blue" "clock_speed" "dual_sim" ...
```

```r
dim(y_train)
```

```
## [1] 1333    4
```

```r
str(y_train)
```

```
##  num [1:1333, 1:4] 0 0 0 0 0 0 1 0 0 1 ...
```

# Buiding and training a dense neural network

Using only the numerical variables, we trained a dense neural network (DNN) to predict the price range.

The DNN is defined with a single hidden layer consisting of n nodes and d dropout rate.

In our dataset, the input consists of 20 values and the output consists of 4 values. Therefore, the input and output layers have dimensions of 20 and 4, respectively.

For the initial model, we set n = 5 and d = 0.2.


```r
model <- keras_model_sequential()

model %>%
  layer_dense(units = 5, input_shape = 20, activation = "relu") %>%
  layer_dropout(rate = 0.2) %>%  
  layer_dense(units = 4, activation = "softmax")
```

We will use tfruns() to identify the optimal hyperparameter values for the number of nodes (n = 5, 8, 10) and dropout rate (d = 0.2, 0.4).

Below is the declaration of the flags controlling the dropout rate and the number of nodes in the dense layer within a model:

```r
# flags for parameter tuning.
FLAGS <- flags(
  flag_integer('nodes_1', 5, 'First units in dense layer'),
  flag_numeric('dropout_1', 0.2, 'First dropout')
)
```

These flags are then used in the definition of the model.

```r
model <- keras_model_sequential()

model %>%
  layer_dense(units = FLAGS$nodes_1, input_shape = 14, activation = "relu") %>%
  layer_dropout(rate = FLAGS$dropout_1) %>%  
  layer_dense(units = 4, activation = "softmax")
summary(model)
```

```
## Model: "sequential_1"
## ________________________________________________________________________________
##  Layer (type)                       Output Shape                    Param #     
## ================================================================================
##  dense_3 (Dense)                    (None, 5)                       75          
##  dropout_1 (Dropout)                (None, 5)                       0           
##  dense_2 (Dense)                    (None, 4)                       24          
## ================================================================================
## Total params: 99 (396.00 Byte)
## Trainable params: 99 (396.00 Byte)
## Non-trainable params: 0 (0.00 Byte)
## ________________________________________________________________________________
```

```r
model %>% compile(
  optimizer = "adam",
  loss = "categorical_crossentropy",
  metrics = c("accuracy")
)

# select numerical variables

num_x_train <- X_train[,numerical_column_names]
head(num_x_train)
```

```
##      battery_power clock_speed          fc int_memory     m_dep   mobile_wt
## [1,]    -0.9023716   0.8305717 -0.76230402 -1.3802983 0.3406543  1.34891146
## [2,]    -0.4950148  -1.2527509 -0.99264214  1.1547354 0.6873763 -0.12002942
## [3,]    -1.5373020  -1.2527509 -0.53196589  0.4934223 1.3808201  0.13421035
## [4,]    -1.4189637   1.1982169 -0.99264214 -1.2149700 1.0340982 -0.26127373
## [5,]     1.3255743  -0.3949122  2.00175345  0.6587506 0.3406543  0.02121490
## [6,]     1.3255743   0.2178298 -0.07128965 -1.2149700 1.0340982 -0.03528283
##         n_cores          pc  px_height    px_width        ram       sc_h
## [1,] -1.1016958 -1.30542363 -1.4085963 -1.14649730  0.3916055 -0.7847870
## [2,] -0.6646016 -0.64582728  0.5856315  1.70403851  0.4672002  1.1139870
## [3,]  0.2095866 -0.64582728  1.3923360  1.07469943  0.4413873 -0.3100935
## [4,]  0.6466808 -0.15113001  1.2864279  1.23666169  0.5944205  0.8766402
## [5,] -1.1016958  0.67336542  1.2684009 -0.09142885 -0.6575015 -1.0221338
## [6,]  1.5208690  0.01376907 -0.5951316 -0.54029569  1.0101914  0.1646000
##            sc_w    talk_time
## [1,]  0.2830320  1.462127655
## [2,] -0.6351578 -0.734083618
## [3,] -0.8647053 -0.368048406
## [4,]  0.5125795 -0.002013194
## [5,] -0.8647053  0.730057231
## [6,]  0.5125795  1.279110049
```

```r
class(num_x_train)
```

```
## [1] "matrix" "array"
```

```r
str(num_x_train)
```

```
##  num [1:1333, 1:14] -0.902 -0.495 -1.537 -1.419 1.326 ...
##  - attr(*, "dimnames")=List of 2
##   ..$ : NULL
##   ..$ : chr [1:14] "battery_power" "clock_speed" "fc" "int_memory" ...
```


```r
history <- model %>% 
  fit(num_x_train, y_train,
      epochs = 100,
     batch_size = 32,
  validation_split = 0.3
  )
```


```r
plot(history)
```

![](Task1_files/figure-html/unnamed-chunk-12-1.png)<!-- -->

```r
num_x_test <- X_test[,numerical_column_names]
# str(num_x_test)
score <- model %>% evaluate(
  num_x_test, y_test
)
```

```
## 21/21 - 0s - loss: 0.2913 - accuracy: 0.9355 - 55ms/epoch - 3ms/step
```

```r
cat("Test accuracy:", score["accuracy"], "\n")
```

```
## Test accuracy: 0.9355322
```

It appears that there is no overfitting, and the accuracy is high at 0.926.
\newpage

# Comparing models

Now that we have the model prepared, we need to specify the various hyperparameters we want to test. We will explore three different values for the number of nodes units (n = 5, 8, 10) and two different values for the dropout rate (d = 0.2, 0.4), resulting in a total of 6 different runs.

Using tfruns(), we will determine the optimal values of hyperparameters n = 5, 8, 10, and d = 0.2, 0.4.



```r
best_runs <- runs_results %>%
  select(metric_val_accuracy, flag_nodes_1, flag_dropout_1) %>%
  arrange(desc(metric_val_accuracy))

best_runs
```

```
## # A tibble: 43 × 3
##    metric_val_accuracy flag_nodes_1 flag_dropout_1
##                  <dbl>        <int>          <dbl>
##  1               0.938            8            0.2
##  2               0.938           10            0.4
##  3               0.938            8            0.2
##  4               0.935           10            0.2
##  5               0.935            5            0.2
##  6               0.935            8            0.4
##  7               0.93            10            0.2
##  8               0.93            10            0.2
##  9               0.93             8            0.2
## 10               0.928            5            0.2
## # ℹ 33 more rows
```

We observe that the best model is the one that uses 8 nodes and a dropout parameter of 0.2, although it ties with the 10-node model with a dropout parameter of 0.4. 

\newpage

# Implement an autoencoder (AE)

Exclusively focusing on binary variables, we will proceed to implement an autoencoder. An autoencoder is a type of artificial neural network used for unsupervised learning, where the network aims to reconstruct its input at the output layer. In this case, our autoencoder will be designed to encode and decode binary features, capturing important patterns and representations within the data.


```r
cat_x_train <- X_train[,categorical_column_names]
str(cat_x_train)
```

```
##  num [1:1333, 1:6] 0 1 1 1 1 0 1 1 1 0 ...
##  - attr(*, "dimnames")=List of 2
##   ..$ : NULL
##   ..$ : chr [1:6] "blue" "dual_sim" "four_g" "three_g" ...
```

```r
head(cat_x_train)
```

```
##      blue dual_sim four_g three_g touch_screen wifi
## [1,]    0        0      0       0            0    1
## [2,]    1        1      1       1            1    0
## [3,]    1        1      1       1            1    0
## [4,]    1        0      0       1            0    0
## [5,]    1        0      1       1            1    0
## [6,]    0        0      1       1            0    1
```

```r
dim(cat_x_train)
```

```
## [1] 1333    6
```


```r
#### Encoder
model_enc <- keras_model_sequential()
model_enc %>%
layer_dense(units = 8, activation = "relu", input_shape = ncol(cat_x_train))
summary(model_enc)
```

```
## Model: "sequential"
## ________________________________________________________________________________
##  Layer (type)                       Output Shape                    Param #     
## ================================================================================
##  dense (Dense)                      (None, 8)                       56          
## ================================================================================
## Total params: 56 (224.00 Byte)
## Trainable params: 56 (224.00 Byte)
## Non-trainable params: 0 (0.00 Byte)
## ________________________________________________________________________________
```

```r
#### Decoder
model_dec <- keras_model_sequential()
model_dec %>%
layer_dense(units = 8, activation = "relu", input_shape = 8) %>%
layer_dense(units = ncol(cat_x_train), activation = "relu")
summary(model_dec)
```

```
## Model: "sequential_1"
## ________________________________________________________________________________
##  Layer (type)                       Output Shape                    Param #     
## ================================================================================
##  dense_2 (Dense)                    (None, 8)                       72          
##  dense_1 (Dense)                    (None, 6)                       54          
## ================================================================================
## Total params: 126 (504.00 Byte)
## Trainable params: 126 (504.00 Byte)
## Non-trainable params: 0 (0.00 Byte)
## ________________________________________________________________________________
```

```r
#### Autoencoder
model<-keras_model_sequential()
model %>%model_enc%>%model_dec
```

```
## Model: "sequential_2"
## ________________________________________________________________________________
##  Layer (type)                       Output Shape                    Param #     
## ================================================================================
##  sequential (Sequential)            (None, 8)                       56          
##  sequential_1 (Sequential)          (None, 6)                       126         
## ================================================================================
## Total params: 182 (728.00 Byte)
## Trainable params: 182 (728.00 Byte)
## Non-trainable params: 0 (0.00 Byte)
## ________________________________________________________________________________
```

```r
summary(model)
```

```
## Model: "sequential_2"
## ________________________________________________________________________________
##  Layer (type)                       Output Shape                    Param #     
## ================================================================================
##  sequential (Sequential)            (None, 8)                       56          
##  sequential_1 (Sequential)          (None, 6)                       126         
## ================================================================================
## Total params: 182 (728.00 Byte)
## Trainable params: 182 (728.00 Byte)
## Non-trainable params: 0 (0.00 Byte)
## ________________________________________________________________________________
```

```r
# Compile the model
model %>% compile(
  optimizer = 'adam',
  loss = 'mean_squared_error',
  metrics = c("acc")
)

history <- model %>% fit(
x= cat_x_train, y = cat_x_train, # Autoencoder
epochs = 15, batch_size = 128,
validation_split = 0.2
)
plot(history)
```

![](Task1_files/figure-html/unnamed-chunk-17-1.png)<!-- -->


To extract the latent descriptors (encoded representations) of the train and test sets corresponding to the binary variables, we will use the encoder part of the autoencoder model. 



\newpage

# Hybrid price prediction model

Now we can move forward with constructing and training a DNN (Deep Neural Network) to predict the price_range. This DNN will incorporate both the numerical variables and the latent descriptors obtained from the binary variables. 


```r
# Define dimensions
num_features <- 6  # Number of numerical features
encoding_dim <- 8  # Dimension of encoded representation

# Define DNN model
model_dnn <- keras_model_sequential()
model_dnn %>%
  layer_dense(units = 10, input_shape = 22, activation = "relu") %>%
  layer_dropout(rate = 0.4) %>%  
  layer_dense(units = 4, activation = "softmax")
summary(model_dnn)

# Compilmodel_dnn()# Compile the DNN model
model_dnn %>% compile(
  optimizer = "adam",
  loss = "categorical_crossentropy",
  metrics = c("accuracy")
)

# Concatenate numerical features with encoded representations
combined_x_train <- cbind(num_x_train, train_encoded)
combined_x_test <- cbind(num_x_test, test_encoded)

dim(combined_x_train)
dim(combined_x_test)
# Train the DNN model
history <- model_dnn %>% fit(
  x = combined_x_train, 
  y = y_train,
  epochs = 100,
  batch_size = 32,
  validation_split = 0.3
)
```

```r
# Plot training history
plot(history)
```

![](Task1_files/figure-html/unnamed-chunk-20-1.png)<!-- -->

## Results and performance metrics

```r
# Scores on training set
train_scores <- model_dnn %>% evaluate(combined_x_train, y_train)
```

```
## 42/42 - 0s - loss: 0.2720 - accuracy: 0.9325 - 100ms/epoch - 2ms/step
```

```r
cat("Training set score:", train_scores["accuracy"], "\n")
```

```
## Training set score: 0.9324831
```

```r
# Scores on test set
test_scores <- model_dnn %>% evaluate(combined_x_test, y_test)
```

```
## 21/21 - 0s - loss: 0.2875 - accuracy: 0.9220 - 54ms/epoch - 3ms/step
```

```r
cat("Test set score:", test_scores["accuracy"], "\n")
```

```
## Test set score: 0.922039
```

It seems that the model is slightly overfitting, but still achieves an accuracy of 0.914 with the test set, which is very good.


```r
predtest <- model_dnn %>% predict(combined_x_test)
```

```
## 21/21 - 0s - 98ms/epoch - 5ms/step
```

```r
predtest <- max.col(predtest)
y_test <- max.col(y_test)
confusionMatrix(factor(predtest), factor(y_test))
```

```
## Confusion Matrix and Statistics
## 
##           Reference
## Prediction   1   2   3   4
##          1 160  11   0   0
##          2   1 154  13   0
##          3   0   2 140   2
##          4   0   0  23 161
## 
## Overall Statistics
##                                          
##                Accuracy : 0.922          
##                  95% CI : (0.899, 0.9412)
##     No Information Rate : 0.2639         
##     P-Value [Acc > NIR] : < 2.2e-16      
##                                          
##                   Kappa : 0.8961         
##                                          
##  Mcnemar's Test P-Value : NA             
## 
## Statistics by Class:
## 
##                      Class: 1 Class: 2 Class: 3 Class: 4
## Sensitivity            0.9938   0.9222   0.7955   0.9877
## Specificity            0.9783   0.9720   0.9919   0.9544
## Pos Pred Value         0.9357   0.9167   0.9722   0.8750
## Neg Pred Value         0.9980   0.9739   0.9312   0.9959
## Prevalence             0.2414   0.2504   0.2639   0.2444
## Detection Rate         0.2399   0.2309   0.2099   0.2414
## Detection Prevalence   0.2564   0.2519   0.2159   0.2759
## Balanced Accuracy      0.9860   0.9471   0.8937   0.9710
```
Finally, we observe that the model makes the most mistakes when classifying class 2, as it tends to confuse it with classes 1 and 3.
