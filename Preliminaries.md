### Install R packages

```r
install.packages("phytools")
install.packages("ape")

library(phytools)
library(ape)
```

### Additional software

```bash
ms
densitree
```

We will use:

| Purpose | Software |
|--|--|
| Species tree simulation | `phytools` (R) |
| Gene tree simulation | `ms` |
| DNA sequence simulation | `seq-gen` |

If time permits, we will also briefly introduce:

- `SiPhyNetworks` (R)
- `PhyloCoalSimulations` (Julia)

for simulations involving **species networks** and **reticulate evolution**.



# Preliminaries: Software Installation

Before starting the workshop activities, please install the following software.

---

# 1. Install R

R will be used to simulate and visualize species trees.

## Download R

Download from:

- https://cran.r-project.org/

Choose your operating system:

- Windows
- macOS
- Linux

After installation, verify:

```bash
R --version
```

---

# 2. Install RStudio (Recommended)

RStudio provides a convenient interface for R.

Download from:

- https://posit.co/download/rstudio-desktop/

---

# 3. Install Required R Packages

Open R or RStudio and run:

```r
install.packages("phytools")
install.packages("ape")
```

Load the packages:

```r
library(phytools)
library(ape)
```

---

# 4. Install `ms`

`ms` is a coalescent simulator for generating gene trees.

Original software:

- Hudson RR. 2002. Generating samples under a Wright-Fisher neutral model.

---

## macOS (Homebrew)

```bash
brew install ms
```

---

## Linux

Ubuntu/Debian:

```bash
sudo apt install msms
```

If unavailable, compile manually:

```bash
wget https://home.uchicago.edu/~rhudson1/source/mksamples.html
```

---

## Windows

Recommended approaches:

- Windows Subsystem for Linux (WSL)
- Git Bash
- Docker

Alternative:

Download a precompiled executable if available.

---

# 5. Verify `ms` Installation

Run:

```bash
ms 4 2 -T
```

You should see output similar to:

```text
//
((1,2),(3,4));

//
((1,3),(2,4));
```

---

# 6. Optional: Install Julia

Julia is optional but useful for phylogenetic programming exercises.

Download:

- https://julialang.org/downloads/

Verify installation:

```bash
julia --version
```

---

# 7. Optional Julia Packages

Inside Julia:

```julia
using Pkg

Pkg.add("PhyloNetworks")
Pkg.add("Plots")
```

---

# 8. Recommended Workflow

We recommend:

- R / RStudio for species tree simulation
- Terminal for running `ms`
- GitHub for saving scripts and markdown notes

---

# 9. Test Everything

## Test R

```r
library(phytools)

tree <- pbtree(n = 5)
plotTree(tree)
```

A tree figure should appear.

---

## Test `ms`

```bash
ms 4 3 -T
```

You should see several gene trees.

---

# Troubleshooting

## R package installation fails

Try:

```r
install.packages("phytools", dependencies = TRUE)
```

---

## `ms` command not found

This usually means:

- `ms` was not installed
- or it is not in your PATH

Try:

```bash
which ms
```

(macOS/Linux)

---

# What We Will Do in the Workshop

During the activity, we will:

paleobuddy is an R package for species birth-death simulation, complete with the possibility of generating phylogenetic trees and fossil records from the results.