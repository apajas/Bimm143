# Class11: AlphaFold analysis
Alec (200142723)

- [Background](#background)
- [1. HIV-PR Monomer](#1-hiv-pr-monomer)
- [Predicted Alignment Error for
  domains](#predicted-alignment-error-for-domains)
- [RMSF](#rmsf)
  - [AF scores (pLDTT & PAE score
    plots)](#af-scores-pldtt--pae-score-plots)
  - [2. HIV-PR Dimer](#2-hiv-pr-dimer)
    - [RMSD](#rmsd)
    - [RMSF](#rmsf-1)
    - [Residue Conservation](#residue-conservation)
    - [AF pLDDT & PAE score plot](#af-plddt--pae-score-plot)
  - [3. My Find-A-Gene Sequence](#3-my-find-a-gene-sequence)
    - [RMSD](#rmsd-1)
    - [RMSF](#rmsf-2)
    - [Residue Conservation](#residue-conservation-1)
    - [AF pLDDT & PAE score plot](#af-plddt--pae-score-plot-1)

## Background

We ran 3 AlphaFold2 predictions,

- HIV-PR_monomer
- HIV-PR_Dimer -My find-a-gene protein sequence

Here we analyze the resulting models and make some diagnostic plots that
inform on model realibility

## 1. HIV-PR Monomer

\###Read the 5 AF model

``` r
pdb_files <- list.files(path = "HIV_monomer_94b5b",
           full.names = T,
           pattern= ".pdb")
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit = TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIV_monomer_94b5b/HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .        99 
    [Truncated_Name:1]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************* 
                                  51        .         .         .         .        99 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 99 position columns (99 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

Calculate the RMSD of all the models to each other (i.e. pairwise RMSD)

``` r
rd <- rmsd(pdbs,fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-1-1.png)

``` r
# Read a reference PDB structure
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
core <- core.find(pdbs)
```

     core size 98 of 99  vol = 2.231 
     core size 97 of 99  vol = 1.93 
     core size 96 of 99  vol = 1.706 
     core size 95 of 99  vol = 1.456 
     core size 94 of 99  vol = 1.187 
     core size 93 of 99  vol = 0.95 
     core size 92 of 99  vol = 0.722 
     core size 91 of 99  vol = 0.496 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol=0.5)
```

    # 92 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     2   3      2
    2     7  96     90

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="corefit_structures")
```

## Predicted Alignment Error for domains

``` r
library(jsonlite)

# Listing of all PAE JSON files
pae_files <- list.files(path="HIV_monomer_94b5b",
                        pattern=".*model.*\\.json",
                        full.names = TRUE)
```

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)

attributes(pae1)
```

    $names
    [1] "plddt"   "max_pae" "pae"     "ptm"    

``` r
# Per-residue pLDDT scores 
#  same as B-factor of PDB..
head(pae1$plddt) 
```

    [1] 90.75 93.12 91.19 91.94 92.94 92.94

``` r
pae1$max_pae
```

    [1] 16.07812

``` r
pae5$max_pae
```

    [1] 19.59375

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)")
```

![](Class11_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_files/figure-commonmark/unnamed-chunk-11-1.png)

# RMSF

Calculate RMSF - how far apart each amino acid is across all 5 Alphafold
models

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](Class11_files/figure-commonmark/unnamed-chunk-12-1.png)

\###Residue conservation

Read the AF MSA d

``` r
aln_file <- list.files(path="HIV_monomer_94b5b",
                       pattern=".a3m$",
                        full.names = TRUE)
#ln_file
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the `conserv()`
function

``` r
sim <- conserv(aln)
```

Plot this conservation result

``` r
plot(sim, type= "h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-15-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF scores (pLDTT & PAE score plots)

The plDDT scores are stored in the PDB models “B-factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-18-1.png)

## 2. HIV-PR Dimer

``` r
pdb_files2 <- list.files(path = "HIV_dimer_23119",
           full.names = T,
           pattern= ".pdb")
pdbs2 <- pdbaln(pdb_files2, fit = TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

### RMSD

``` r
rd2 <- rmsd(pdbs2,fit=T)
```

    Warning in rmsd(pdbs2, fit = T): No indices provided, using the 198 non NA positions

``` r
library(pheatmap)

colnames(rd2) <- paste0("m",1:5)
rownames(rd2) <- paste0("m",1:5)
pheatmap(rd2)
```

![](Class11_files/figure-commonmark/unnamed-chunk-21-1.png)

### RMSF

``` r
rf2 <- rmsf(pdbs2$xyz)
plot.bio3d(rf2)
```

![](Class11_files/figure-commonmark/unnamed-chunk-22-1.png)

### Residue Conservation

``` r
aln_file2 <- list.files(path="HIV_dimer_23119",
                       pattern=".a3m$",
                        full.names = TRUE)
aln2 <- read.fasta(aln_file2[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

``` r
sim2 <- conserv(aln2)
```

``` r
plot(sim2, type= "h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-25-1.png)

``` r
con2 <- consensus(aln2, cutoff = 0.9)
con2$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
m2.pdb <- read.pdb(pdb_files2[1])
#Dimer so two diff chains
occ <- c(vec2resno(sim2[1:99], m2.pdb$atom$resno[m2.pdb$atom$chain == "A"]),
         vec2resno(sim2[1:99], m2.pdb$atom$resno[m2.pdb$atom$chain == "B"]))
write.pdb(m2.pdb, o=occ, file="m2_conserv.pdb")
```

### AF pLDDT & PAE score plot

``` r
plotb3(pdbs2$b[1,], typ="l", lwd=2)
points(pdbs2$b[2,], typ="l", col="red")
points(pdbs2$b[3,], typ="l", col="blue")
points(pdbs2$b[4,], typ="l", col="darkgreen")
points(pdbs2$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-28-1.png)

## 3. My Find-A-Gene Sequence

``` r
pdb_files3 <- list.files(path = "Find_a_gene_e860c",
           full.names = T,
           pattern= ".pdb")
pdbs3 <- pdbaln(pdb_files3, fit = TRUE, exefile="msa")
```

    Reading PDB files:
    Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb
    Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb
    Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb
    Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 2   name: Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 3   name: Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 4   name: Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: Find_a_gene_e860c/Find_a_gene_e860c_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb 

### RMSD

``` r
rd3 <- rmsd(pdbs3,fit=T)
```

    Warning in rmsd(pdbs3, fit = T): No indices provided, using the 134 non NA positions

``` r
library(pheatmap)

colnames(rd3) <- paste0("m",1:5)
rownames(rd3) <- paste0("m",1:5)
pheatmap(rd3)
```

![](Class11_files/figure-commonmark/unnamed-chunk-31-1.png)

### RMSF

``` r
rf3 <- rmsf(pdbs3$xyz)
plot.bio3d(rf3)
```

![](Class11_files/figure-commonmark/unnamed-chunk-32-1.png)

### Residue Conservation

``` r
aln_file3 <- list.files(path="Find_a_gene_e860c",
                       pattern=".a3m$",
                        full.names = TRUE)
aln3 <- read.fasta(aln_file3[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
sim3 <- conserv(aln3)
```

``` r
plot(sim3, type= "h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-35-1.png)

``` r
con3 <- consensus(aln3, cutoff = 0.9)
con3$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [145] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [163] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [181] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [199] "-" "-" "-" "-" "-" "-"

``` r
m3.pdb <- read.pdb(pdb_files3[1])
occ <- vec2resno(sim[1:134], m3.pdb$atom$resno)
write.pdb(m3.pdb, o=occ, file="m3_conserv.pdb")
```

### AF pLDDT & PAE score plot

``` r
plotb3(pdbs3$b[1,], typ="l", lwd=2)
points(pdbs3$b[2,], typ="l", col="red")
points(pdbs3$b[3,], typ="l", col="blue")
points(pdbs3$b[4,], typ="l", col="darkgreen")
points(pdbs3$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-38-1.png)
