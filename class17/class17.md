# Class 17: Population Analysis
Alec (200143723

- [Section 4: Population Scale
  Analysis](#section-4-population-scale-analysis)

## Section 4: Population Scale Analysis

One sample is obviously not enough to know what is happening in a
population. You are interested in assessing genetic differences on a
population scale.

So, you processed about ~230 samples and did the normalization on a
genome level. Now, you want to find whether there is any association of
the 4 asthma-associated SNPs (rs8067378…) on ORMDL3 expression.

How many samples do we have?

``` r
expr <- read.table("rs8067378_ENSG00000172057.6.txt")
head(expr)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
nrow (expr)
```

    [1] 462

> Q13: Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes. Hint: The read.table(),summary() and boxplot()
> functions will likely be useful here. There is an example R script
> online to be used ONLY if you are struggling in vein. Note that you
> can find the medium value from saving the output of the boxplot()
> function to an R object and examining this object. There is also the
> medium() and summary() function that you can use to check your
> understanding.

``` r
table(expr$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
tapply(expr$exp, expr$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

> Q14: Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3?

The A/A genotype typically have a higher ORMDL expression than G/G and
the SNP does affect the expression because A/G is in the middle between
those two which means that the A increases expression while G decreases
expression.

Lets make a box plot

``` r
library(ggplot2)
```

``` r
ggplot(expr) + 
  aes(geno, exp, fill=geno)+
  geom_boxplot(notch=TRUE)+
  geom_jitter(width=0.2, alpha=0.4)+
  theme_classic()
```

![](class17_files/figure-commonmark/unnamed-chunk-6-1.png)
