# regexcite

The goal of regexcite is to make regular expressions more exciting! 
It provides convenience functions to make some common tasks with string
manipulation and regular expressions a bit easier.

## Installation

You can install the development version of regexcite from GitHub: 

```r
# install.packages("devtools")
devtools::install_github("raymondww/regexcite")
```

## Usage

```r
library(regexcite)

x <- "alfa,bravo,charlie,delta"
strsplit1(x, split = ",")
#> [1] "alfa"    "bravo"   "charlie" "delta"

str_split_one(x, pattern = ",")
#> [1] "alfa"    "bravo"   "charlie" "delta"
```
