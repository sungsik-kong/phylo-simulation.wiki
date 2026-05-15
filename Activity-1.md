# Computational Activity: Species Trees and Gene Trees

## Goal

In this activity, we will simulate:

1. A **species tree** using a birth-death/Yule process
2. Different species trees by changing speciation and extinction rates
3. **gene trees** inside a species tree using the coalescent simulator `ms`

The main idea is:

> The species tree describes population/species history, while gene trees describe the ancestry of sampled genes within that history.

---

# 1. Simulating Species Trees in R

We will use the R package `phytools`.

```r
install.packages("phytools")
library(phytools)
```

---

# 2. Yule Model

The Yule model is a pure-birth model.

That means:

- species can split
- species do not go extinct

```r
set.seed(1)

species_tree_yule <- pbtree(
  b = 1.0,
#  d = 0.0,
  n = 10
#  t = 1
)

plot(species_tree_yule)
title("Species tree under a Yule model")
```

Here:

- `b` = speciation rate
- `d` = extinction rate
- `n` = number of species

---

# 3. Changing the Speciation Rate

Try a lower speciation rate:

```r
species_tree_low_birth <- pbtree(
  b = 0.2,
  d = 0.0,
  n = 10
)

plot(species_tree_low_birth)
title("Lower speciation rate")
```

Try a higher speciation rate:

```r
species_tree_high_birth <- pbtree(
  b = 2.0,
  d = 0.0,
  n = 10
)

plot(species_tree_high_birth)
title("Higher speciation rate")
```

## Question

How does changing the speciation rate affect the shape of the tree?

---

# 4. Birth-Death Model

Now allow extinction.

```r
species_tree_birth_death <- pbtree(
  b = 1.0,
  d = 0.5,
  n = 10
)

plot(species_tree_birth_death)
title("Species tree under a birth-death model")
```

Here:

- `b = 1.0` means lineages split
- `d = 0.5` means lineages can go extinct

---

# 5. Comparing Trees

Try several parameter combinations:

```r
parameter_sets <- list(
  c(b = 1.0, d = 0.0),
  c(b = 1.0, d = 0.2),
  c(b = 1.0, d = 0.8),
  c(b = 2.0, d = 0.5)
)

par(mfrow = c(2, 2))

for (params in parameter_sets) {
  tree <- pbtree(
    b = params["b"],
    d = params["d"],
    n = 10
  )
  
  plot(tree, main = paste("b =", params["b"], ", d =", params["d"]))
}

par(mfrow = c(1, 1))
```

---

# 6. Writing the Species Tree to Newick

To use the tree in other programs, write it as a Newick file.

```r
write.tree(species_tree_yule, file = "species_tree_yule.tre")
```

Check the Newick string:

```r
species_tree_yule
```

---

# 7. Gene Trees and the Coalescent

A species tree gives the history of species.

But genes evolve inside that species tree.

Because of the coalescent process, gene trees may differ from the species tree.

This is especially common when:

- speciation events are close together
- ancestral populations are large
- there is incomplete lineage sorting

---

# 8. Simulating Gene Trees Using `ms`

The program `ms` simulates gene trees under the coalescent.

Basic structure:

```bash
ms nsam nreps [options]
```

Example:

```bash
ms 4 5 -T
```

This means:

- `4` sampled gene copies
- `5` replicate simulations
- `-T` prints gene trees

---

# 9. Simple Example: Four Samples

Run:

```bash
ms 4 10 -T
```

This generates 10 gene trees for 4 samples.

Example output may look like:

```text
//
[tree length] ((1,2),(3,4));
```

Each replicate is one possible gene tree.

---

# 10. Linking Species Trees and Gene Trees

To simulate gene trees inside a species tree, we need to specify:

- population splitting times
- which sampled lineages belong to which species
- effective population size
- number of gene tree replicates

For example, suppose we have 3 species:

```text
((A,B),C);
```

One possible `ms` command structure is:

```bash
ms 3 100 -T \
-I 3 1 1 1 \
-ej 1.0 2 1 \
-ej 2.0 3 1
```

This means:

- `3` sampled gene copies
- `100` gene tree replicates
- `-T` prints gene trees
- `-I 3 1 1 1` creates 3 populations with 1 sample each
- `-ej 1.0 2 1` merges population 2 into population 1 at time 1.0
- `-ej 2.0 3 1` merges population 3 into population 1 at time 2.0

This corresponds to a species tree where A and B are closer relatives than C.

---

# 11. Activity

## Step 1

Generate a Yule species tree in R:

```r
library(phytools)

species_tree <- pbtree(
  b = 1.0,
  d = 0.0,
  n = 5
)

plot(species_tree)
write.tree(species_tree, file = "species_tree.tre")
```

---

## Step 2

Generate several species trees with different rates:

```r
tree1 <- pbtree(b = 0.5, d = 0.0, n = 5)
tree2 <- pbtree(b = 1.0, d = 0.0, n = 5)
tree3 <- pbtree(b = 1.0, d = 0.5, n = 5)

par(mfrow = c(1, 3))
plot(tree1, main = "b = 0.5, d = 0.0")
plot(tree2, main = "b = 1.0, d = 0.0")
plot(tree3, main = "b = 1.0, d = 0.5")
par(mfrow = c(1, 1))
```

---

## Step 3

Simulate gene trees with `ms`:

```bash
ms 3 20 -T -I 3 1 1 1 -ej 1.0 2 1 -ej 2.0 3 1
```

---

## Step 4

Change the internal branch length.

Short internal branch:

```bash
ms 3 20 -T -I 3 1 1 1 -ej 1.0 2 1 -ej 1.2 3 1
```

Long internal branch:

```bash
ms 3 20 -T -I 3 1 1 1 -ej 1.0 2 1 -ej 3.0 3 1
```

---

# 12. Discussion Questions

1. Do all gene trees match the species tree?
2. What happens when the internal branch is short?
3. What happens when the internal branch is long?
4. How does this relate to incomplete lineage sorting?
5. Why do we need many loci instead of one gene tree?

---

# Key Takeaway

Species trees and gene trees are connected, but they are not the same thing.

The species tree describes the history of populations or species.

The coalescent process describes the random ancestry of genes inside that history.

Because of this randomness, different genes can have different trees.

---


# Additional Activity: Comparing Tree Depths

We can also compare how deep the trees are under different parameters.

```r
library(phytools)

tree1 <- pbtree(b = 0.5, d = 0.0, n = 5)
tree2 <- pbtree(b = 1.0, d = 0.0, n = 5)
tree3 <- pbtree(b = 1.0, d = 0.5, n = 5)

par(mfrow = c(1, 3))

plot(tree1, main = "b = 0.5, d = 0.0")
plot(tree2, main = "b = 1.0, d = 0.0")
plot(tree3, main = "b = 1.0, d = 0.5")

par(mfrow = c(1, 1))
```

Now compare the total depth of each tree.

```r
max(nodeHeights(tree1))
max(nodeHeights(tree2))
max(nodeHeights(tree3))
```

## Questions

1. Which tree is deepest?
2. Which tree has more recent speciation events?
3. Does increasing the speciation rate always produce the same tree shape?
4. How does extinction change the appearance of the tree?

---

# Additional Activity: Counting Gene Tree Topologies

Now let us examine how often gene trees match the species tree.

Suppose the species tree is:

```text
((1,2),3);
```

There are three possible rooted gene tree topologies:

1. `((1,2),3)` → matches the species tree
2. `((1,3),2)` → discordant
3. `((2,3),1)` → discordant

---

## Step 1: Short Internal Branch

Run:

```bash
ms 3 20 -T -I 3 1 1 1 -ej 1.0 2 1 -ej 1.2 3 1
```

Count how many gene trees belong to each topology.

| Gene tree topology | Count |
|---|---|
| ((1,2),3) |   |
| ((1,3),2) |   |
| ((2,3),1) |   |

---

## Step 2: Long Internal Branch

Run:

```bash
ms 3 20 -T -I 3 1 1 1 -ej 1.0 2 1 -ej 3.0 3 1
```

Again, count the topologies.

| Gene tree topology | Count |
|---|---|
| ((1,2),3) |   |
| ((1,3),2) |   |
| ((2,3),1) |   |

---

## Questions

1. Which condition produced more discordant gene trees?
2. Why does a short internal branch increase discordance?
3. Which condition produced more agreement with the species tree?
4. How does this relate to incomplete lineage sorting?

---

# Key Observation

Short internal branches produce more incomplete lineage sorting.

As a result, gene trees are more likely to disagree with the species tree.

Long internal branches give lineages more time to coalesce, increasing agreement between gene trees and the species tree.

---

#densitree
#laura's shiny app
