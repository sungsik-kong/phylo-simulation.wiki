# Activity 1: Species Trees and Gene Trees

> ## Goal
>
> In this activity, we will simulate and compare:
>
> 1. Species trees under different evolutionary models
> 2. Gene trees evolving inside a species tree
> 3. How gene tree variation reflects incomplete lineage sorting

# Required Software

## Required Software

Detailed installation instructions are available on the **Preliminary** page.

| Software | Purpose |
|---|---|
| `phytools` | Species tree simulation and visualization |
| `ape` | Reading, writing, and manipulating phylogenetic trees |
| `ms` | Coalescent and gene tree simulation |
| `DensiTree` | Visualizing many gene trees simultaneously |


---

# 1. Species Tree Simulation

## 1a. Birth-only model: Yule process

The Yule model is a pure-birth model.

- Lineages can split
- Lineages do not go extinct

### R script

```r
library(phytools)
library(ape)

set.seed(1)

species_tree_yule <- pbtree(
  b = 1.0,
  d = 0.0,
  n = 10
)

plot(species_tree_yule)
title("Species tree under a Yule model")

write.tree(species_tree_yule, file = "species_tree_yule.tre")

species_tree_yule
```

---

## 1b. Birth-death model

Now allow extinction.

### R script

```r
set.seed(2)

species_tree_birth_death <- pbtree(
  b = 1.0,
  d = 0.5,
  n = 10
)

plot(species_tree_birth_death)
title("Species tree under a birth-death model")

write.tree(
  species_tree_birth_death,
  file = "species_tree_birth_death.tre"
)

species_tree_birth_death
```

### Questions

1. How does extinction change the tree shape?
2. Does the tree become more balanced or imbalanced?

---

## 1c. Long and short time scales

### R script

```r
set.seed(3)

tree_short_time <- pbtree(
  b = 1.0,
  d = 0.0,
  t = 1
)

tree_long_time <- pbtree(
  b = 1.0,
  d = 0.0,
  t = 5
)

par(mfrow = c(1, 2))

plot(tree_short_time, main = "Short time")
plot(tree_long_time, main = "Long time")

par(mfrow = c(1, 1))
```

### Compare tree depths

```r
max(nodeHeights(tree_short_time))
max(nodeHeights(tree_long_time))
```

### Questions

1. Which tree is deeper?
2. Which tree has longer branches?

---

## 1d. Small and large number of species

### R script

```r
set.seed(4)

tree_small_n <- pbtree(
  b = 1.0,
  d = 0.0,
  n = 5
)

tree_large_n <- pbtree(
  b = 1.0,
  d = 0.0,
  n = 30
)

par(mfrow = c(1, 2))

plot(tree_small_n, main = "Small n = 5")

plot(
  tree_large_n,
  main = "Large n = 30",
  cex = 0.5
)

par(mfrow = c(1, 1))
```

### Questions

1. Which tree is easier to interpret?
2. How does increasing `n` affect complexity?

---

## 1e. Comparing species trees

### R script

```r
set.seed(5)

tree1 <- pbtree(b = 0.5, d = 0.0, n = 10)
tree2 <- pbtree(b = 1.0, d = 0.0, n = 10)
tree3 <- pbtree(b = 1.0, d = 0.5, n = 10)
tree4 <- pbtree(b = 2.0, d = 0.8, n = 10)

par(mfrow = c(2, 2))

plot(tree1, main = "b = 0.5, d = 0.0")
plot(tree2, main = "b = 1.0, d = 0.0")
plot(tree3, main = "b = 1.0, d = 0.5")
plot(tree4, main = "b = 2.0, d = 0.8")

par(mfrow = c(1, 1))
```

### Compare tree depths

```r
tree_depths <- c(
  tree1 = max(nodeHeights(tree1)),
  tree2 = max(nodeHeights(tree2)),
  tree3 = max(nodeHeights(tree3)),
  tree4 = max(nodeHeights(tree4))
)

tree_depths
```

### Questions

1. Which tree is deepest?
2. Which tree has the most recent speciation events?
3. Does increasing speciation rate always produce the same tree shape?

---

# 2. Gene Tree Simulation

## Background

Species trees describe the history of species.

Gene trees describe the ancestry of sampled genes inside those species.

Because of the coalescent process, gene trees may differ from the species tree.

This is especially common when:

- internal branches are short
- ancestral populations are large
- incomplete lineage sorting occurs

---

## 2a. Gene tree simulation 1: basic coalescent

The program `ms` simulates gene trees under the coalescent.

### Basic command

```bash
ms nsam nreps [options]
```

### Example

```bash
ms 4 10 -T
```

This means:

- `4` sampled gene copies
- `10` replicate simulations
- `-T` prints gene trees

### Save output

```bash
ms 4 10 -T > gene_trees_basic.txt
```

---

## 2b. Gene tree simulation 2: short internal branch

Suppose the species tree is:

```text
((1,2),3);
```

### ms simulation

```bash
ms 3 100 -T \
-I 3 1 1 1 \
-ej 1.0 2 1 \
-ej 1.2 3 1 \
> gene_trees_short_internal_branch.txt
```

### Interpretation

A short internal branch gives lineages little time to coalesce.

This increases incomplete lineage sorting.

---

## 2c. Gene tree simulation 3: long internal branch

### ms simulation

```bash
ms 3 100 -T \
-I 3 1 1 1 \
-ej 1.0 2 1 \
-ej 3.0 3 1 \
> gene_trees_long_internal_branch.txt
```

### Interpretation

A long internal branch gives lineages more time to coalesce.

This increases agreement between gene trees and the species tree.

---

## 2d. Evaluation: counting gene tree topologies

Create an R script called:

```text
count_gene_tree_topologies.R
```

### R script

```r
library(ape)

count_topologies <- function(file_name) {

  lines <- readLines(file_name)

  tree_lines <- lines[grepl("^\\[", lines)]

  tree_strings <- sub(
    "^\\[[^\\]]+\\]",
    "",
    tree_lines
  )

  trees <- read.tree(text = tree_strings)

  reference_12 <- read.tree(
    text = "((1,2),3);"
  )

  reference_13 <- read.tree(
    text = "((1,3),2);"
  )

  reference_23 <- read.tree(
    text = "((2,3),1);"
  )

  counts <- c(
    "((1,2),3)" = 0,
    "((1,3),2)" = 0,
    "((2,3),1)" = 0
  )

  for (tree in trees) {

    if (
      all.equal.phylo(
        tree,
        reference_12,
        use.edge.length = FALSE
      )
    ) {

      counts["((1,2),3)"] <-
        counts["((1,2),3)"] + 1

    } else if (
      all.equal.phylo(
        tree,
        reference_13,
        use.edge.length = FALSE
      )
    ) {

      counts["((1,3),2)"] <-
        counts["((1,3),2)"] + 1

    } else if (
      all.equal.phylo(
        tree,
        reference_23,
        use.edge.length = FALSE
      )
    ) {

      counts["((2,3),1)"] <-
        counts["((2,3),1)"] + 1
    }
  }

  return(counts)
}

short_counts <- count_topologies(
  "gene_trees_short_internal_branch.txt"
)

long_counts <- count_topologies(
  "gene_trees_long_internal_branch.txt"
)

short_counts
long_counts
```

### Plot topology counts

```r
barplot(
  rbind(short_counts, long_counts),
  beside = TRUE,
  legend.text = c(
    "Short internal branch",
    "Long internal branch"
  ),
  main = "Gene tree topology counts",
  ylab = "Count"
)
```

### Run the script

```bash
Rscript count_gene_tree_topologies.R
```

---

## 2e. DensiTree visualization

DensiTree visualizes many gene trees simultaneously.

### Extract only Newick trees

```bash
grep "^\[" \
gene_trees_short_internal_branch.txt \
| sed 's/^\[[^]]*\]//' \
> short_gene_trees.tre
```

```bash
grep "^\[" \
gene_trees_long_internal_branch.txt \
| sed 's/^\[[^]]*\]//' \
> long_gene_trees.tre
```

### Open in DensiTree

```bash
densitree short_gene_trees.tre
```

```bash
densitree long_gene_trees.tre
```

### Questions

1. Which dataset shows more disagreement?
2. Which dataset produces a sharper consensus?
3. Why do overlapping lines indicate uncertainty?

---

# Discussion Questions

1. Do all gene trees match the species tree?
2. What happens when the internal branch is short?
3. What happens when the internal branch is long?
4. Which condition produces more discordant gene trees?
5. Why do we need many loci instead of one gene tree?

---

# Key Takeaway

Species trees describe the history of populations or species.

Gene trees describe the ancestry of sampled genes inside that species history.

Because of the coalescent process, different genes may have different trees.

Short internal branches produce more incomplete lineage sorting, causing more disagreement between gene trees and the species tree.