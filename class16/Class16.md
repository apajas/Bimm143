# Class 16: Analyzing sequencing data in the cloud
Alec(200143723

- [Background](#background)
- [!! Remember to STOP your AWS
  instance!!!](#-remember-to-stop-your-aws-instance)
- [GitHub Copilot Play](#github-copilot-play)
- [q: What is the definition of standard
  error?](#q-what-is-the-definition-of-standard-error)
- [a: The standard error is the standard deviation of the sampling
  distribution of a
  statistic.](#a-the-standard-error-is-the-standard-deviation-of-the-sampling-distribution-of-a-statistic)

## Background

In this class we will learn how to analyze sequecing data in the cloud
using AWS (Amazon Web Services).

To start a new instance we visit https://awsed.ucsd.edu/ and followed
the instructions from class15(our last lab)

The connection instructions from the AWS webpage:

> Q1. Can I build and connect to a AWS instance?

The connnection instructions from the AWS webpage

    chmod 400 "bimm143_alecp05.pem"
    ssh -i "bimm143_alecp05.pem" ubuntu@ec2-100-23-57-234.us-west-2.compute.amazonaws.com

``` bash
KEY=~/Downloads/alecp05.pem
ssh -i "bimm143_alecp05.pem" ubuntu@ec2-100-23-57-234.us-west-2.compute.amazonaws.com
```

ssh -i \$KEY \$SERVER

First move or `cd` to where my keyfile is `cd ~/Downloads`

Check this cd worked with `pwd`: `pwd`

Then run the `ssh` connnection command:
`ssh -i "bimm143_alecp05.pem" ubuntu@ec2-100-23-57-234.us-west-2.compute.amazonaws.com`

> Q2. Can we transfer a file from our new AWS computer back to my
> laptop?

In a new terminal on my laptop I will: First move or `cd` to where my
keyfile is `cd ~/Downloads`

Check this cd worked with `pwd`: `pwd`

Then run the `scp` connection command:
`scp -i $KEY $SERVER:remote_file local_file`

scp -r -i KEY=~/Downloads/alecp05.pem ssh “bimm143_alecp05.pem”
ubuntu@ec2-100-23-57-234.us-west-2.compute.amazonaws.com:~/\*\_quant .

> Q3. Can I transfer a local file to my remote AWS instance

Go to where the file is `cd ~/Downloads` Then check the file is there
with `ls` Now I can `scp` to the remote machine:

scp -i \$KEY local.md \$SERVER:.
`scp -i "bimm143_alecp05.pem" local.md ubuntu@ec2-100-23-57-234.us-west-2.compute.amazonaws.com:.`

> Q4. Can I transfer a local file to my remote AWS instance and name it
> `torture.md`?
> `scp -i "bimm143_alecp05.pem" local.md ubuntu@ec2-100-23-57-234.us-west-2.compute.amazonaws.com:torture.md`

------------------------------------------------------------------------

## !! Remember to STOP your AWS instance!!!

-On <https://awsed.ucsd.edu/> -Find your running instance -Click
*Instance State* \> *Stop*

This will “suspend” so we stop being charged for resources

------------------------------------------------------------------------

# GitHub Copilot Play

``` r
#Make a vector x with 1:5
x = 1:5

# Add 10 to x
x + 10
```

    [1] 11 12 13 14 15

Plot x

``` r
plot(x)
```

![](Class16_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
# q: what is the definition of variance
```

17. what is the definition of variance? variance

# q: What is the definition of standard error?

# a: The standard error is the standard deviation of the sampling distribution of a statistic.

> Q. Write an R function called `gc_content()` with the help of GitHub
> Copilot.

First we make a test nucleotide sequence where I know what the answer
should be?

``` r
s1 <- "ATGC"
```

Now we can call the function `gc_content()` on this sequence. The GC
content is the percentage of nucleotides in a DNA sequence that are
either guanine (G) or cytosine (C).

``` r
gc_content <- function(sequence) {
  # Convert the sequence to uppercase to ensure consistency
  sequence <- toupper(sequence)
  
  # Count the number of G and C nucleotides
  gc_count <- sum(strsplit(sequence, NULL)[[1]] %in% c("G", "C"))
  
  # Calculate the GC content as a percentage
  gc_percentage <- (gc_count / nchar(sequence)) * 100
  
  return(gc_percentage)
}
```

Test our funciton with the test sequence:

``` r
gc_content(s1)
```

    [1] 50

Test on a longer sequence `s2` that is 30 characters long and has a
known GC content of 50%:

``` r
s2 <- "ATGCATGCATGCATGCATGCATGCATGC"
nchar(s2)
```

    [1] 28

``` r
gc_content(s2)
```

    [1] 50

------------------------------------------------------------------------

Transfering data

``` r
library(tximport)

# setup the folder and file-names to read
folders <- dir(pattern="SRR21568*")
samples <- sub("_quant", "", folders)
files <- file.path( folders, "abundance.h5" )
names(files) <- samples
```

``` r
files
```

    named character(0)

``` r
list.files()
```

    [1] "Class16.md"        "Class16.pdf"       "Class16.qmd"      
    [4] "Class16.rmarkdown" "Class16.Rproj"     "Class16_files"    
    [7] "test"             
