# Activity 1: Species Trees and Gene Trees

 ## Goal

 In this activity, we will simulate and compare:
 1. Species trees under different evolutionary models
 2. Gene trees evolving inside a species tree
 3. How gene tree variation reflects incomplete lineage sorting

## Required Software

Detailed installation instructions are available on the [Preliminary](Preliminary) page.

| Software | Type | Purpose |
|---|---|---|
| `phytools` | R package | Species tree simulation and visualization |
| `ape` | R package | Reading, writing, and manipulating phylogenetic trees |
| `ms` | Command-line software | Coalescent and gene tree simulation |
| `DensiTree` | Standalone software | Visualizing many gene trees simultaneously |


---

# 1. Species Tree Simulation

## 1.1. Birth-only model: Yule process

The **Yule process** is a simple stochastic model of species evolution in which lineages split through speciation events over time, but extinction is not allowed. In this model, each lineage independently gives rise to a new descendant lineage at a constant speciation rate. As time progresses, the number of lineages increases through repeated branching events.

Because only branching events occur and extinction is excluded, the Yule process is also called a **pure-birth model**. The Yule process is one of the most widely used models for simulating species trees in phylogenetics because it provides a simple mathematical description of diversification over evolutionary time. Although real evolutionary histories often include extinction and changing diversification rates, the Yule model serves as a useful starting point for understanding how phylogenetic trees are generated and how branching patterns emerge.

In the script below, we simulate a species tree under the Yule (pure-birth) model using the R package `phytools`. First, we load the required R packages for phylogenetic analysis and tree manipulation. We set a random seed because the tree simulation is stochastic. It ensures that the same simulated tree is generated each time the script is run with the same seed, making the analysis reproducible. Next, we simulate a species tree with 10 species `(n = 10)` under a constant speciation rate `(b = 1.0)` and no extinction `(d = 0.0)`. The simulated tree is stored as an R object. Finally, we visualize the tree, add a figure title, and save the tree to a Newick file so it can be used in other phylogenetic software.

```r
# Load packages for phylogenetic analysis and tree manipulation
library(phytools)
library(ape)

# Set random seed for reproducibility
set.seed(1)

# Simulate a species tree under the Yule (pure-birth) model
species_tree_yule <- pbtree(
  b = 1.0,   # speciation rate
  d = 0.0,   # extinction rate
  n = 10     # number of species (tips)
)

# Plot the simulated tree
plot(species_tree_yule)

# Add a title to the figure
title("Species tree under a Yule model")

# Write the tree to a Newick file
write.tree(
  species_tree_yule,
  file = "species_tree_yule.tre"
)

# Print the tree in the R console
species_tree_yule
```
<details>
<summary><span style="color:#1f6feb;"><strong>Example output</strong></span></summary>

<br>

![](https://github.com/sungsik-kong/phylo-simulation/blob/ef52fe311a5778f71b4d3e900b1fbfeb3dbc9dda/Figures/activity1a.png)

</details>

## Exercise

1. Fix `b = 1.0` and change `n = 10` to `n = 30`.
   - How does the simulated tree differ from the original tree?
   - Is the larger tree easier or harder to interpret visually?

<details>
<summary><span style="color:#1f6feb;"><strong>Show Answer</strong></span></summary>

- When `n` is increased from `10` to `30`, the simulated tree contains more species (tips) and becomes larger and more complex.

- The larger tree usually has:
  1. more branching events
  2. more internal nodes
  3. a denser visual appearance

- As the number of species increases, the tree often becomes harder to interpret visually because more branches and labels must be displayed.

</details>


2. Changing the speciation rate `b` from `1.0` to `0.2` and then to `2.0`.
   - How does changing the speciation rate affect the topology of the tree?
   - Which simulation produces more recent branching events?

<details>
<summary><span style="color:#1f6feb;"><strong>Show Answer</strong></span></summary>

- Lower speciation rates (for example, `b = 0.2`) tend to produce trees with fewer recent branching events and longer branches.

- Higher speciation rates (for example, `b = 2.0`) tend to produce trees with more frequent branching events and shorter intervals between speciation events.

- The simulation with the higher speciation rate (`b = 2.0`) usually produces more recent branching events.
</details>



## 1.2. Birth-death model

The **birth-death model** extends the Yule process by allowing both speciation and extinction events. In this model, lineages can split into new descendant lineages through speciation, but they can also disappear through extinction. Because both speciation and extinction occur, the birth-death model is often considered a more realistic model of macroevolution than the pure-birth Yule process as extinction can strongly influence the shape, balance, and branching patterns of phylogenetic trees.

In the script below, we simulate a species tree under a birth-death model. We again set a random seed to ensure reproducibility. Next, we simulate a species tree with 10 species `(n = 10)` under a constant speciation rate `(b = 1.0)` and a nonzero extinction rate `(d = 0.2)`. The simulated tree is then visualized, labeled, and written to a Newick file for use in other phylogenetic software.

```r
# Set random seed for reproducibility
set.seed(2)

# Simulate a species tree under a birth-death model
species_tree_birth_death <- pbtree(
  b = 1.0,   # speciation rate
  d = 0.2,   # extinction rate
  n = 10     # number of species (tips)
)

# Plot the simulated tree
plot(species_tree_birth_death)

# Add a title to the figure
title("Species tree under a birth-death model")

# Write the tree to a Newick file
write.tree(
  species_tree_birth_death,
  file = "species_tree_birth_death.tre"
)

# Print the tree in the R console
species_tree_birth_death
```

<details>
<summary><span style="color:#1f6feb;"><strong>Example output</strong></span></summary>

<br>

![](https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/activity1b.png)

</details>

In a birth-death simulation, `n = 10` means that the process stops when there are 10 **extant taxa**, or 10 lineages alive at the present time. However, because extinction is allowed, some lineages may have existed in the past and then gone extinct before the present. Therefore, the full simulated tree can contain more than 10 tips if extinct lineages are also shown. To focus only on the species alive at the present, we can remove extinct lineages and plot only the extant taxa adding `extant.only=TRUE` option (as shown below) when running `pbtree()` from `phytools`.

```r
# Simulate a species tree under a birth-death model and only retain the extant taxa
species_tree_birth_death <- pbtree(
  b = 1.0,   # speciation rate
  d = 0.2,   # extinction rate
  n = 10,     # number of species (tips)
  extant.only=TRUE
)
```
<details>
<summary><span style="color:#1f6feb;"><strong>Example output</strong></span></summary>

<br>

![](https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/activity1bb.png)

</details>

## Exercise

1. Fix `b = 1.0` and increase the extinction rate `d` from `0.2` to `0.5`.
   - How does increasing extinction affect the shape of the tree?
   - Does the tree appear more balanced or imbalanced?

<details>
<summary><span style="color:#1f6feb;"><strong>Show Answer</strong></span></summary>

- Increasing the extinction rate generally produces trees with fewer surviving lineages and more uneven branching patterns.

- Higher extinction rates may create:
  1. longer isolated branches
  2. fewer recently diverged lineages
  3. a more irregular tree structure

- The tree often appears more imbalanced because some lineages survive while others disappear through extinction.

- In some simulations, no tree may be produced because all lineages go extinct before reaching the target number of extant taxa.

</details>

2. Fix `d = 0.5` and increase the number of species from `n = 10` to `n = 30`.
   - How does the larger tree compare to the original tree?
   - Is the effect of extinction easier or harder to observe in larger trees?

<details>
<summary><span style="color:#1f6feb;"><strong>Show Answer</strong></span></summary>

- Increasing the number of species produces a larger and more complex tree with more branching events and internal nodes.

- In larger trees, the effects of extinction are often easier to observe because differences in branch lengths and tree balance become more visually apparent.

- However, larger trees can also become harder to interpret because of the increased number of branches and labels.

</details>


## 1.3. Comparing species trees

In this final species tree simulation, we compare several trees generated under different combinations of speciation rate `b` and extinction rate `d`. This allows us to see how changing diversification parameters can affect tree depth, branching patterns, and overall tree shape. Note because these simulations are stochastic, each tree is only one possible outcome under the chosen parameters. Even with the same values of `b`, `d`, and `n`, different runs can produce different tree shapes.

```r
# Set random seed for reproducibility
set.seed(5)

# Simulate six species trees with different birth and death rates
tree1 <- pbtree(b = 0.5, d = 0.2, n = 30)
tree2 <- pbtree(b = 0.5, d = 0.5, n = 30)
tree3 <- pbtree(b = 1.0, d = 0.2, n = 30)
tree4 <- pbtree(b = 1.0, d = 0.5, n = 30)
tree5 <- pbtree(b = 2.0, d = 0.2, n = 30)
tree6 <- pbtree(b = 2.0, d = 0.5, n = 30)

# Plot the six trees together
par(mfrow = c(3, 2))
plot(tree1, main = "b = 0.5, d = 0.2")
plot(tree2, main = "b = 0.5, d = 0.5")
plot(tree3, main = "b = 1.0, d = 0.2")
plot(tree4, main = "b = 1.0, d = 0.5")
plot(tree5, main = "b = 2.0, d = 0.2")
plot(tree6, main = "b = 2.0, d = 0.5")

# Reset plotting layout
par(mfrow = c(1, 1))

# Compute tree depths
tree_depths <- c(
  tree1 = max(nodeHeights(tree1)),
  tree2 = max(nodeHeights(tree2)),
  tree3 = max(nodeHeights(tree3)),
  tree4 = max(nodeHeights(tree4)),
  tree5 = max(nodeHeights(tree5)),
  tree6 = max(nodeHeights(tree6))
)

# Plot tree depths
plot(
  1:6,
  tree_depths,
  xaxt = "n",
  xlab = "Simulation",
  ylab = "Tree depth",
  main = "Comparison of Tree Depths"
)

axis(1, at = 1:6, labels = 1:6)
```

<details>
<summary><span style="color:#1f6feb;"><strong>Example output</strong></span></summary>

<br>

![](https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/activity1e.png)

</details>

## Exercise

1. Compare the six simulated trees.
   - Which tree is deepest?
   - How do different combinations of speciation rate `b` and extinction rate `d` affect tree shape?
   - Does using the same parameters always produce the same tree shape?

<details>
<summary><span style="color:#1f6feb;"><strong>Show Answer</strong></span></summary>

- The deepest tree is the one with the largest value in `tree_depths`.

- Trees with higher speciation rates often have more frequent branching events because lineages split more rapidly.

- Trees with higher extinction rates may appear more irregular or imbalanced because some lineages disappear before the present.

- The overall tree shape depends on the combination of speciation rate `b`, extinction rate `d`, and stochastic variation in the simulation.

- Using the same parameters does not always produce the same tree shape unless the same random seed is used.

</details>






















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