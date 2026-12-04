# Class 13: RNA Seq Analysis with DESeq2
Alec (200143723)

- [Background](#background)
- [Data Import](#data-import)
- [Analysis](#analysis)
- [Our Plan](#our-plan)
- [DEseq2 Analysis](#deseq2-analysis)
- [Summary Figure](#summary-figure)
- [Save our results so far](#save-our-results-so-far)

## Background

Today we will do our first RNASeq analysis of a dataset from a study of
a common synthetic glucocorticoid, called dexamethasone, on airway
smooth muscle cells.

## Data Import

There are two input CSV files to read, the first is so-called “counts”
data the 2nd is metadata about the design of the experiment (i.e. the
columns in “counts”):

``` r
counts <- read.csv("airway_scaledcounts.csv", row.names=1)
metadata <- read.csv("airway_metadata.csv")
```

``` r
head(counts)
```

                    SRR1039508 SRR1039509 SRR1039512 SRR1039513 SRR1039516
    ENSG00000000003        723        486        904        445       1170
    ENSG00000000005          0          0          0          0          0
    ENSG00000000419        467        523        616        371        582
    ENSG00000000457        347        258        364        237        318
    ENSG00000000460         96         81         73         66        118
    ENSG00000000938          0          0          1          0          2
                    SRR1039517 SRR1039520 SRR1039521
    ENSG00000000003       1097        806        604
    ENSG00000000005          0          0          0
    ENSG00000000419        781        417        509
    ENSG00000000457        447        330        324
    ENSG00000000460         94        102         74
    ENSG00000000938          0          0          0

``` r
head(metadata)
```

              id     dex celltype     geo_id
    1 SRR1039508 control   N61311 GSM1275862
    2 SRR1039509 treated   N61311 GSM1275863
    3 SRR1039512 control  N052611 GSM1275866
    4 SRR1039513 treated  N052611 GSM1275867
    5 SRR1039516 control  N080611 GSM1275870
    6 SRR1039517 treated  N080611 GSM1275871

> Q1. How many genes are in this dataset?

``` r
nrow(counts)
```

    [1] 38694

> Q2. How many ‘control’ cell lines do we have?

``` r
ncol(counts)
```

    [1] 8

``` r
table(metadata$dex)
```

    control treated 
          4       4 

## Analysis

``` r
head(counts)
```

                    SRR1039508 SRR1039509 SRR1039512 SRR1039513 SRR1039516
    ENSG00000000003        723        486        904        445       1170
    ENSG00000000005          0          0          0          0          0
    ENSG00000000419        467        523        616        371        582
    ENSG00000000457        347        258        364        237        318
    ENSG00000000460         96         81         73         66        118
    ENSG00000000938          0          0          1          0          2
                    SRR1039517 SRR1039520 SRR1039521
    ENSG00000000003       1097        806        604
    ENSG00000000005          0          0          0
    ENSG00000000419        781        417        509
    ENSG00000000457        447        330        324
    ENSG00000000460         94        102         74
    ENSG00000000938          0          0          0

## Our Plan

We want to compare “control vs”treated (i.e. no-drug vs drug
experiments). We can calculate the mean count value for every gene
(rows) in all 4 “control” experiments and compare it to the mean “count”
value in all “treated experiments (i.e. columns).

1.  Extract all “control” columns
2.  Calculate the mean for each row (gene) of these columns
3.  Do the ame for “treated” to get a `treated.mean`

``` r
control.inds <- metadata$dex == "control"
```

``` r
control.counts <- counts[,control.inds]
dim(control.counts)
```

    [1] 38694     4

``` r
control.mean <-rowMeans(control.counts)
```

``` r
treated.mean <- rowMeans( counts[, metadata$dex == "treated"])
```

> Q3. How would you make the above code in either approach more robust?
> Is there a function that could help here?

``` r
control <- metadata[metadata[,"dex"]=="control",]
control.counts <- counts[,control.inds]
control.mean <- rowMeans( control.counts )
head(control.mean)
```

    ENSG00000000003 ENSG00000000005 ENSG00000000419 ENSG00000000457 ENSG00000000460 
             900.75            0.00          520.50          339.75           97.25 
    ENSG00000000938 
               0.75 

> Q4. Follow the same procedure for the treated samples (i.e. calculate
> the mean per gene across drug treated samples and assign to a labeled
> vector called treated.mean)

``` r
treated.mean <- rowMeans( counts[, metadata$dex == "treated"])
head(treated.mean)
```

    ENSG00000000003 ENSG00000000005 ENSG00000000419 ENSG00000000457 ENSG00000000460 
             658.00            0.00          546.00          316.50           78.75 
    ENSG00000000938 
               0.00 

For easy book-keeping lets store these two mean values together in one
data.frame called `mycounts`

``` r
meancounts <- data.frame(control.mean, treated.mean)
```

> Q5. Make a plot with with base R or ggplot2 of treated vs control mean
> values

``` r
plot(meancounts)
```

![](Class13_files/figure-commonmark/unnamed-chunk-15-1.png)

> Q5 (b).You could also use the ggplot2 package to make this figure
> producing the plot below. What geom\_?() function would you use for
> this plot?

``` r
library(ggplot2)

ggplot(meancounts)+
  aes(control.mean,treated.mean)+
  geom_point(alpha=3)
```

![](Class13_files/figure-commonmark/unnamed-chunk-16-1.png)

> Q.6 Re-draw or re-plot these on a log-log axis scale

``` r
plot(meancounts, log="xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](Class13_files/figure-commonmark/unnamed-chunk-17-1.png)

We can compare the mean values of treated and control in terms of “log
fold change values”. Typically we use log2 units of “treated/control”:

``` r
#No change = 0
log2(20/20)
```

    [1] 0

``` r
#Up 
log2(40/20)
```

    [1] 1

``` r
#Down
log2(20/40)
```

    [1] -1

Let’s add our log2 Fold Change `log2fc` values to our `meancounts` data
frame.

``` r
meancounts$log2fc <- log2(meancounts$treated.mean / 
                            meancounts$control.mean)
```

``` r
head(meancounts)
```

                    control.mean treated.mean      log2fc
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000005         0.00         0.00         NaN
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000938         0.75         0.00        -Inf

A common threshold for calling a gene “up regulated” is a log2fc value
of +2. For “down regulated” it is -2.

First filter out zero count genes - as we can’t say anything about them
if we don’t have any count data for them.

``` r
zero.vals <- which(meancounts[,1:2]==0, arr.ind=TRUE)

to.rm <- unique(zero.vals[,1])
mycounts <- meancounts[-to.rm,]
head(mycounts)
```

                    control.mean treated.mean      log2fc
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000971      5219.00      6687.50  0.35769358
    ENSG00000001036      2327.00      1785.75 -0.38194109

> Q7.What is the purpose of the arr.ind argument in the which() function
> call above? Why would we then take the first column of the output and
> need to call the unique() function?

The purpose of the arr.ind argument in the which() function call is to
make sure that it returns the row/columns to zeros and unique() help
differentiate and remove the columns/rows with the same number. \>Q8.
How many genes are “up regulated” at +2 or above?

``` r
sum(mycounts$log2fc >= 2)
```

    [1] 314

> Q9. Using the down.ind vector above can you determine how many down
> regulated genes we have at the greater than 2 fc level?

``` r
sum(mycounts$log2fc <= -2)
```

    [1] 485

> Q10.Do you trust these results? Why or why not?

I do not trust these results because we need to find the significance
(p-value)

## DEseq2 Analysis

Let’s do this properly and put a P-value on these diffferences to keep
our inner stats nerd happy!!!!

``` r
library(DESeq2)
```

To use DESeq2 we need to have our input data (our `counts` and
`metadata`) stored together in a specific format that DESeq uses.

``` r
## Set up for DESeq
dds <- DESeqDataSetFromMatrix(countData = counts,
                              colData = metadata,
                              design = ~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

Now we can run the main analysis with the `DESeq()` function:

``` r
dds <- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

We can get our main results table from this `dds` object with the
`results()` function:

``` r
res <- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195     -0.3507030  0.168246 -2.084470 0.0371175
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160      0.2061078  0.101059  2.039475 0.0414026
    ENSG00000000457 322.664844      0.0245269  0.145145  0.168982 0.8658106
    ENSG00000000460  87.682625     -0.1471420  0.257007 -0.572521 0.5669691
    ENSG00000000938   0.319167     -1.7322890  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163035
    ENSG00000000005        NA
    ENSG00000000419  0.176032
    ENSG00000000457  0.961694
    ENSG00000000460  0.815849
    ENSG00000000938        NA

## Summary Figure

A common plot in this type of work combins log2fc values and adjusted
P-Values together into one figure to highlight genes to focus on that
both change alot in expression values and that change is significant.
Some folks call this a volcano plot.

``` r
ggplot(res) +
  aes(log2FoldChange, padj)+
  geom_point()
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class13_files/figure-commonmark/unnamed-chunk-30-1.png)

``` r
ggplot(res) +
  aes(log2FoldChange, -log(padj))+
  geom_point()+
  geom_vline(xintercept = -2, col = "red")+
  geom_vline(xintercept = +2, col = "red")+
  geom_hline(yintercept = -log(0.05), col = "red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class13_files/figure-commonmark/unnamed-chunk-31-1.png)

Add color to our volcano plot to more clearly highlight the subset of
genes that we will take forward next day to further analysis….

## Save our results so far

``` r
write.csv(res, file="my_results.csv")
```
