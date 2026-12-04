# Class 6: R functions
Alec (200143723)

- [Background](#background)
- [A first function](#a-first-function)
- [A generate_dna() function](#a-generate_dna-function)
- [A new generate protein function](#a-new-generate-protein-function)

## Background

All functions in R have at least 3 things:

-a *name* (we pick that and use it to call the function) -input
*arguments*(one or more comma seperated inputs that go inside the
brackets when we call the function) -the *body* (the lines of R code
that do the work of the function)

## A first function

Here we will create a function `add()` to add numbers together.

> **Q1a.** Your first version of the function should add two input
> numbers together. For example, add(4, 7) should return 11. \[1 pt\]

``` r
add <- function(x, y=0) {
  x + y
}
```

Let’s text our new function

``` r
add(4,7)
```

    [1] 11

How about:

``` r
add(10)
```

    [1] 10

``` r
add <- function(x, y=0, z=0) {
  x + y
}
```

``` r
add(10, 10, 100)
```

    [1] 20

> **Q1b** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4, 7) and add( c(4,7,10) ). \[1 pt

``` r
add <- function(x, y=0) {
  sum(x + y)
}
```

``` r
add(4,7)
```

    [1] 11

``` r
add( c(4,7,10))
```

    [1] 21

> **Q1c.** Finally, on your own (outside of class) create a third
> version of your function that can add any number of inputs that the
> user provides. For example, add(1, 2, 3, -4) should return 2. Hint:
> explore the … (dots) argument or the base R function sum(). \[2 pts\]

``` r
add <- function(...) {
  sum(...)
}
```

``` r
add(1,2,3,-4)
```

    [1] 2

For Homework!

## A generate_dna() function

Write a function `generate_dna()` that returns a random DNa sequence of
a length specified by the user.

> **Q2a.** Your first version should return a multi-element vector of
> single character nucleotides. For example generate_dna(6) might return
> “A”, “T”, “T”, “G”, “A”, “C”. \[1 pt\]

Useful base R function that you may (or may not) find useful for this
lab include: `sample()`, `paste()`, `paste0()`, `if()`, `for()`,
`sapply()`, `nchar()`, and `cat()`.

The `sample()` function looks useful. There are two **required
arguments** (i.e. inputs I must give that dont have a default value)

``` r
sample(x= 1:10, size=1)
```

    [1] 9

We can use this with “A” “C” “G” and “T” as input x to make random
nucleotides sequences:

``` r
sample(x= c("A","C", "G","T"), size = 6, replace = TRUE)
```

    [1] "C" "T" "A" "T" "A" "A"

Cool! We have a working snippet of code that does something useful! This
can serve as the “body” of our first `generate_dna()` function.

``` r
generate_dna <- function(len){
  sample(x=c("A","C","G", "T"), size= len, replace= TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "C" "T" "C" "A" "A" "A"

> **Q2b.** Your second version should optionally be able to return
> either a multi-element vector of single character nucleotides (as
> before) or a single character string (not a vector of single letters
> but a singe vector of multiple letters). For example “AAGGCTG”. \[1
> pt\]

The functions `paste()`, `paste0`,and `if()` might be useful here..

``` r
paste(c("A", "C", "A"), collapse = "")
```

    [1] "ACA"

``` r
flag <- TRUE
if(flag){
  cat("Look at me! We are in here")
} else {
  cat("NOooooo!")
}
```

    Look at me! We are in here

Let’s combine these two things into our new improved function:

``` r
##Multi-element nucleotide vector
generate_dna <- function(len, collapse= FALSE){
  s <- sample(x=c("A","C","G", "T"), size= len, replace= TRUE)
  if(collapse){
  #Make a single element vector
  paste(s, collapse = "")
  s <- cat("You picked TRUE!!!")
  #cat("You picked TRUE!!!")
  }
  return(s)
}
```

``` r
generate_dna(6, collapse = TRUE)
```

    You picked TRUE!!!

    NULL

``` r
generate_dna(6, collapse = F)
```

    [1] "A" "C" "A" "T" "C" "T"

``` r
generate_dna(6)
```

    [1] "A" "G" "A" "T" "C" "T"

> **Q2c:** Finally, create a final version of your function that prints
> out a FASTA format sequence with an id line indicating the sequence
> length. For example:

``` r
len <- 90
paste(">length", len, sep = "")
```

    [1] ">length90"

``` r
##Multi-element nucleotide vector
generate_dna <- function(len, fasta = FALSE){
  s <- sample(x=c("A","C","G", "T"), size= len, replace= TRUE)
  if(fasta){
    #Make a single element vector
    s <- paste(s, collapse = "")
  #Add a FAST >id line
    id <- paste(">length", len, sep="")
    s <- paste(id, s, sep = "\n")
    cat(s)
  }
  return(s)
}
```

``` r
x <- generate_dna(10, fasta=T)
```

    >length10
    TTCCGCCGCT

2

``` r
cat(x)
```

    >length10
    TTCCGCCGCT

## A new generate protein function

> **Q3.** Write a function `generate_protein()` that returns a random
> peptide/protein sequence of a length specified by the user. For
> example `generate_protein(6)` might return “WQRTAG”.

``` r
#From page 1 of lab-sheet
aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")
```

``` r
generate_protein <- function(len, fasta = FALSE){
#The 20 standard
aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", 
 "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")
#Multi element nucletide vector
  s <- sample(x=aa, size= len, replace= TRUE)
  if(fasta){
    #Make a single element vector
    s <- paste(s, collapse = "")
 
   #Add a FAST >id line
    id <- paste(">length", len, sep="")
    s <- paste(id, s, "\n", sep = "\n")
    cat(s)
  }
  return(s)
}
```

``` r
generate_protein(10, fasta = F)
```

     [1] "C" "H" "R" "P" "N" "I" "A" "N" "S" "R"

> **Q4.**Adapt and use your generate_protein() function to generate a
> series of random protein sequences ranging from 6 to 13 amino acids in
> length (one sequence per length). Take advantage of the base R
> function `for()` or `sapply()` so that you do not have to call
> generate_protein() eight times by hand.

``` r
x <- generate_protein(6, fasta=T)
```

    >length6
    QGEVKK

``` r
x <- generate_protein(7, fasta=T)
```

    >length7
    SGVQGKF

``` r
x <- generate_protein(8, fasta=T)
```

    >length8
    DQKIHNIW

``` r
x <- generate_protein(9, fasta=T)
```

    >length9
    ISQMTEQAW

``` r
x <- generate_protein(10, fasta=T)
```

    >length10
    IPQYISSDYR

``` r
x <- generate_protein(11, fasta=T)
```

    >length11
    YKINRTRPMKP

``` r
x <- generate_protein(12, fasta=T)
```

    >length12
    NCTNFHMHEGWH

``` r
x <- generate_protein(13, fasta=T)
```

    >length13
    DMRGMRSCEEKSI

We can do this with a `for()` loop:

``` r
for(i in 1:10){
  cat(i, "\n")
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
for(len in 6:13){
  cat("length =", len, "\n")
  x <- generate_protein(len, fasta=T)
}
```

    length = 6 
    >length6
    INGGST

    length = 7 
    >length7
    DDCDKEG

    length = 8 
    >length8
    FQYRVVDQ

    length = 9 
    >length9
    PSHVYWVLL

    length = 10 
    >length10
    QQKDQHFHEC

    length = 11 
    >length11
    VEDAWTKVRDK

    length = 12 
    >length12
    NQYVHQNMFCEW

    length = 13 
    >length13
    ELEQNDGNYRGYN

``` r
sapply(3:13, generate_protein, fasta=T)
```

    >length3
    PQL

    >length4
    KQFG

    >length5
    VDQCP

    >length6
    GVQTAG

    >length7
    GTKECTG

    >length8
    VCTKSVPI

    >length9
    YLIHCSNRH

    >length10
    LWRRSFATMC

    >length11
    TWNAFHVVLDI

    >length12
    NVLQCRNWLAYF

    >length13
    WCRVWEPIFTIWL

     [1] ">length3\nPQL\n\n"            ">length4\nKQFG\n\n"          
     [3] ">length5\nVDQCP\n\n"          ">length6\nGVQTAG\n\n"        
     [5] ">length7\nGTKECTG\n\n"        ">length8\nVCTKSVPI\n\n"      
     [7] ">length9\nYLIHCSNRH\n\n"      ">length10\nLWRRSFATMC\n\n"   
     [9] ">length11\nTWNAFHVVLDI\n\n"   ">length12\nNVLQCRNWLAYF\n\n" 
    [11] ">length13\nWCRVWEPIFTIWL\n\n"

\##BLASTp search against nr - are our peptides “unique in nature”

> **Q5.**Take your FASTA-formatted peptides from Q4 and run them as a
> single BLASTp search against the Non-redundant protein sequences (nr)
> database at https://blast.ncbi.nlm.nih.gov/. For this question do not
> restrict the organism (leave the Organism field blank so that the full
> nr database is searched).

| Length | %cov | %ide  | Unique (Y/N) |
|--------|------|-------|--------------|
| 6      | 100  | 100   | N            |
| 7      | 100  | 100   | N            |
| 8      | 88   | 100   | Y            |
| 9      | 100  | 88.89 | Y            |
| 10     | 90   | 88.89 | Y            |
| 11     | 73   | 100   | Y            |
| 12     | 83   | 90    | Y            |
| 13     | 77   | 90    | Y            |

> **Q5a.**At which sequence length do your randomly generated peptides
> start to look “unique in nature” (i.e. no 100% coverage + 100%
> identity hit)? \[1 pt\]

At sequence length 8, my generated peptides started to look “unique in
nature” because although the identity was 100%, the coverage was at 88%.

> **Q5b.** Speculate why very short random peptides are almost always
> found in nr, while longer ones typically are not. Your answer should
> refer both to the size of the sequence space (20𝐿 for a peptide of
> length 𝐿) and to the size of the known protein universe. \[1 pt\]

I think that the short random peptides are always found in nr rather
than the longer ones, because of 20 L where the length is correlated to
how many matches could be found. For example, a longer peptide would be
seen as unique in the grand scheme of the universe, because there would
be more sequence combinations compared to short peptides which do not
need as much requirements.

> **Q6a**In 3–6 sentences total and using your Q5 data and the reasoning
> from Q5b, what do you think this minimum length is and why might it be
> a bad design choice for the immune system to present very short
> peptides? \[3 pts\]

Based on Q5 data and reasoning from Q5b, the minimum length is a length
of 8 because it is the start of where the unique peptides begin. Longer
peptides have more combination while small peptides typically have less
opportunity for sequence combination due to the 20 L in which 20 is the
amount of amino acids there is. With both of these factors coming into
play, I believe that having a short peptides would be bad to present for
the short peptides because accidental matches could occur that can
physically attack healthy tissues due to the immune system not being
able to tell the difference.
