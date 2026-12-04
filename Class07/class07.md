# Class 7: Machine Learning 1
Alec (200143723)

- [Background](#background)
- [K-means](#k-means)
- [Hierarchical Clustering](#hierarchical-clustering)
  - [Analysis of UK food data](#analysis-of-uk-food-data)
  - [Data import](#data-import)
  - [Pairs plots and heatmaps](#pairs-plots-and-heatmaps)

## Background

Today we will explore some core machine learning methodds that are very
popular in bioinformatics. These include **clustering** and
**dimensionallity reduction**.

## K-means

The main function in “base R” for K-means clustering is called
`kmeans()`

Before we go too deep let’s make up some “simple” data that we cc an
cluster and know if we are getting good results or not. To do this we
can use the `rnorm()` function:

``` r
rnorm(10)
```

     [1]  0.25886872  0.19092208  1.13193094 -1.11953050  1.26071955 -0.36941957
     [7]  0.57099707  0.50599872  0.41882685 -0.01232902

``` r
hist( rnorm(1000))
```

![](class07_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at -3 and a second set with a mean of +3

``` r
tmp <- c( rnorm(30, mean = -3), rnorm(30, mean= +3))

x <- cbind(x=tmp, y=rev(tmp))
x
```

                   x          y
     [1,] -3.6807236  2.7975237
     [2,] -0.7225439  4.7177013
     [3,] -2.5812958  4.0551609
     [4,] -3.3314250  1.6031118
     [5,] -2.4900906  3.8771189
     [6,] -2.6795057  2.2334835
     [7,] -2.7115980  2.5756622
     [8,] -0.2112475  3.9566973
     [9,] -4.1801013  2.9110707
    [10,] -2.7666880  2.5002145
    [11,] -2.2878425  3.6892660
    [12,] -3.4073107  3.8499291
    [13,] -2.9283497  4.2268955
    [14,] -1.7786983  3.9802718
    [15,] -3.2194721  1.2566160
    [16,] -0.8504189  5.0436876
    [17,] -2.9932823  1.5729152
    [18,] -4.5609828  2.5945442
    [19,] -2.4937477  2.1443140
    [20,] -3.4475514  4.0086333
    [21,] -2.9188728  3.3660010
    [22,] -1.8075086  1.9761918
    [23,] -4.0692867  4.5947976
    [24,] -2.4671923  2.5487054
    [25,] -3.8495835  2.2856996
    [26,] -5.3277226  4.5046330
    [27,] -4.0809998  2.3255060
    [28,] -2.0821592  1.9872200
    [29,] -3.0214399  3.2139557
    [30,] -1.0311578  1.8846663
    [31,]  1.8846663 -1.0311578
    [32,]  3.2139557 -3.0214399
    [33,]  1.9872200 -2.0821592
    [34,]  2.3255060 -4.0809998
    [35,]  4.5046330 -5.3277226
    [36,]  2.2856996 -3.8495835
    [37,]  2.5487054 -2.4671923
    [38,]  4.5947976 -4.0692867
    [39,]  1.9761918 -1.8075086
    [40,]  3.3660010 -2.9188728
    [41,]  4.0086333 -3.4475514
    [42,]  2.1443140 -2.4937477
    [43,]  2.5945442 -4.5609828
    [44,]  1.5729152 -2.9932823
    [45,]  5.0436876 -0.8504189
    [46,]  1.2566160 -3.2194721
    [47,]  3.9802718 -1.7786983
    [48,]  4.2268955 -2.9283497
    [49,]  3.8499291 -3.4073107
    [50,]  3.6892660 -2.2878425
    [51,]  2.5002145 -2.7666880
    [52,]  2.9110707 -4.1801013
    [53,]  3.9566973 -0.2112475
    [54,]  2.5756622 -2.7115980
    [55,]  2.2334835 -2.6795057
    [56,]  3.8771189 -2.4900906
    [57,]  1.6031118 -3.3314250
    [58,]  4.0551609 -2.5812958
    [59,]  4.7177013 -0.7225439
    [60,]  2.7975237 -3.6807236

``` r
plot(x)
```

![](class07_files/figure-commonmark/unnamed-chunk-4-1.png)

Now try `kmeans()` on this input data `x`

``` r
k <- kmeans(x, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  3.076073 -2.799293
    2 -2.799293  3.076073

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 71.90909 71.90909
     (between_SS / total_SS =  87.8 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get the results we can use `k$size` etc. to access each component
result:

> Q. How many points are in each cluster

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What “component” of your results object details cluster centers?

``` r
k$center
```

              x         y
    1  3.076073 -2.799293
    2 -2.799293  3.076073

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col=c(2, 3))
```

![](class07_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
plot(x, col=k$cluster)
points(k$centers, col="blue", pch=15)
```

![](class07_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster center.

``` r
k4 <- kmeans(x, centers = 4)
plot(x, col=k4$cluster)
points(k4$centers, col="blue",pch=15)
```

![](class07_files/figure-commonmark/unnamed-chunk-11-1.png)

> **N.B.** You need to tell K-means the number of clusters (i.e. set
> `centers=2`)!!

One approach is to try different values for `centers` and then pick the
best one:

``` r
ans <- NULL

for(i in 1:10){
  #cat(i, "\n")
  km <- kmeans(x, centers = i)
  ans <- c(ans, km$tot.withinss)
}
```

``` r
plot(ans, typ= "o",
     xlab="Number of clusters",
     ylab="Total sum of Squares Disstance")
```

![](class07_files/figure-commonmark/unnamed-chunk-13-1.png)

## Hierarchical Clustering

The main function in “base” R for Hierarchical Clustering is called
`hclust()`

This function does not take your “raw” data for clustering. You must
first build a “distance matrix” from your data and pass this as input
for `hcluster()`.

``` r
d <- dist(x)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="red")
```

![](class07_files/figure-commonmark/unnamed-chunk-15-1.png)

Once we have our `hclust` object (our “tree” or “cluster dendrogram”) we
can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` arguments to `cutree()`

``` r
cutree(hc, k=4)
```

     [1] 1 2 1 1 1 1 1 2 1 1 1 1 1 1 1 2 1 1 1 1 1 2 1 1 1 1 1 2 1 2 3 4 3 4 4 4 4 4
    [39] 3 4 4 4 4 4 3 4 4 4 4 4 4 4 3 4 4 4 4 4 3 4

> Q. Make a plot of input data `x` with your clusters from `hclust()`
> (i.e colored by cluster membership from cutting the tree)?

``` r
cutree(hc,k=4)
```

     [1] 1 2 1 1 1 1 1 2 1 1 1 1 1 1 1 2 1 1 1 1 1 2 1 1 1 1 1 2 1 2 3 4 3 4 4 4 4 4
    [39] 3 4 4 4 4 4 3 4 4 4 4 4 4 4 3 4 4 4 4 4 3 4

``` r
grps <- cutree(hc, h=8)
plot(x,col=grps)
```

![](class07_files/figure-commonmark/unnamed-chunk-18-1.png)

\##Principial Component Analysis (PCA)

PCA is a dimensionality reduction method that is popular for revealing
patterns in complex datasets.

### Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

### Data import

The data is made available in CSV format so we can use `read.csv()`:

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame named x? What
> R functions could you use to answer this questions?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

> Q2. Which approach to solving the ‘row-names problem’ mentioned above
> do you prefer and why? Is one approach more robust than another under
> certain circumstances?

We fixed this by adding the command row.names = 1

some plots:

``` r
# Using base R
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q3: Changing what optional argument in the above barplot() function
> results in the following plot?

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-22-1.png)

### Pairs plots and heatmaps

One plot that can be useful for relatively small dataset is a `pairs()`
plot: \>Q5: We can use the pairs() function to generate all pairwise
plots for our countries. Can you make sense of the following code and
resulting figure? What does it mean if a given point lies on the
diagonal for a given plot?

When a point lies on the diagnonal of a plot, that means that the
country have a certain similarity in their patterns for food.

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-23-1.png)

> **Key point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](class07_files/figure-commonmark/unnamed-chunk-24-1.png)

\##PCA to the rescue

The main function in “base” R for PCA is called `prcomp()`

This function will require the transpose of our dataset

``` r
pca <- prcomp( t(x) )
```

We can see how well or PCA results are doing in terms of the **variance
captures** from the original data in each PCA.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot)

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -4.894696e-14
    Wales     -240.52915 -224.646925 -56.475555  5.700024e-13
    Scotland   -91.86934  286.081786 -44.415495 -7.460785e-13
    N.Ireland  477.39164  -58.901862  -4.877895  2.321303e-13

> Q7. Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points.

``` r
library(ggplot2)

df <- as.data.frame(pca$x)
df$Country <- rownames(df)

ggplot(pca$x)+
  aes(PC1,PC2, label = rownames(pca$x))+
  geom_point(size = 3)+
  geom_text(vjust = -0.5)+
  xlim(-270, 500) +
  xlab("PC1")+
  ylab("PC2")+
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-29-1.png)

> Q8. Customize your plot so that the colors of the country names match
> the colors in our UK and Ireland map and table at start of this
> document.

``` r
ggplot(pca$x)+
  aes(PC1,PC2, label = rownames(pca$x))+
  geom_point(col= c( "yellow", "red", "blue", "darkgreen"), size = 3)+
  geom_text(vjust = -0.5)+
  xlim(-270, 500) +
  xlab("PC1")+
  ylab("PC2")+
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-30-1.png)

A “loadings” plot can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our result object:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.694538519
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.489884628
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.279023718
    Fish                -0.084414983 -0.050754947  0.03906481 -0.008483145
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.076097502
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.034101334
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248 -0.090972715
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237 -0.039901917
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.016719075
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902  0.030125166
    Processed_Veg       -0.036488269 -0.045451802  0.05289191 -0.013969507
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.184072217
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.191926714
    Beverages           -0.026187756 -0.030560542 -0.04135860  0.004831876
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.103508492
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.316290619
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001847469

``` r
v <- round( pca$sdev^2/sum(pca$sdev^2) * 100 )
v
```

    [1] 67 29  4  0

``` r
z <- summary(pca)
z$importance
```

                                 PC1       PC2      PC3          PC4
    Standard deviation     324.15019 212.74780 73.87622 3.175833e-14
    Proportion of Variance   0.67444   0.29052  0.03503 0.000000e+00
    Cumulative Proportion    0.67444   0.96497  1.00000 1.000000e+00

``` r
variance_df <- data.frame(
  PC = factor(paste0("PC", 1:length(v)), levels = paste0("PC", 1:length(v))),
  Variance = v
)

ggplot(variance_df) +
  aes(x = PC, y = Variance) +
  geom_col(fill = "steelblue") +
  xlab("Principal Component") +
  ylab("Percent Variation") +
  theme_bw() +
  theme(axis.text.x = element_text(angle = 0))
```

![](class07_files/figure-commonmark/unnamed-chunk-34-1.png)

``` r
ggplot(pca$rotation)+
  aes(PC1, row.names(pca$rotation))+
  geom_col()
```

![](class07_files/figure-commonmark/unnamed-chunk-35-1.png)

``` r
ggplot(pca$rotation) +
  aes(x = PC1, 
      y = reorder(rownames(pca$rotation), PC1)) +
  geom_col(fill = "steelblue") +
  xlab("PC1 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](class07_files/figure-commonmark/unnamed-chunk-36-1.png)

> Q9: Generate a similar ‘loadings plot’ for PC2. What two food groups
> feature prominantely and what does PC2 maninly tell us about?

The two food groups featured prominantely is the soft drinks and
alcholic drinks and the PC2 tells us what the country dislikes to likes
of a certain variable/item.

``` r
ggplot(pca$rotation) +
  aes(x = PC2, 
      y = reorder(rownames(pca$rotation), PC2)) +
  geom_col(fill = "steelblue") +
  xlab("PC2 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](class07_files/figure-commonmark/unnamed-chunk-37-1.png)
