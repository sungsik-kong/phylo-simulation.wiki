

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