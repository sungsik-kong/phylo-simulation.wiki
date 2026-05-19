# 1. From Species Trees to Gene Trees

A species tree represents the evolutionary history of species. However, genes within those species also have their own evolutionary histories, known as **gene trees**. Importantly, gene trees do not always match the species tree, and the coalescent process helps explain why these differences occur.

In coalescent theory, we often think backward in time. Rather than asking how species split into descendant species, we instead ask where present-day gene copies originated. As genetic lineages are traced backward through ancestral populations, they eventually merge into common ancestors. This merging process is called **coalescence**.

For example, consider the following species tree:
```text
Species tree: (((Human,Chimpanzee),Gorilla),Orangutan);
```

One might expect genes to follow the same evolutionary history as the species tree.

```text
Gene tree 1: (((Human,Chimpanzee),Gorilla),Orangutan);
```

However, individual genes can sometimes produce different gene trees due to processes such as incomplete lineage sorting.

```text
Gene tree 2: (((Human,Gorilla),Chimpanzee),Orangutan);
```

```text
Gene tree 3: (((Chimpanzee,Gorilla),Human),Orangutan);
```
or

```text
Gene tree 4: ((Chimpanzee,Gorilla),(Human,Orangutan));
```
and many other possibilities.

These differences occur because ancestral populations may simultaneously contain multiple genetic lineages, and the genealogical history of a particular gene is influenced by random ancestry patterns like random survival or loss of ancestral alleles or genetic drift.

# 2. Gene tree-Species tree conflict

When gene trees differ from the species tree due to these stochastic ancestral processes, the phenomenon is called **Incomplete Lineage Sorting (ILS)**. ILS is especially common when speciation events occur rapidly in succession, leaving little time for genetic lineages to coalesce within ancestral populations before additional speciation events occur.

This has important implications for phylogenetic inference. Different genes may support different evolutionary histories, meaning that a single gene tree is often insufficient for accurately reconstructing species relationships. As a result, modern phylogenetics increasingly relies on genome-scale datasets and statistical models that jointly consider species trees, gene trees, and coalescent processes.

Importantly, discordance among gene trees is not caused only by ILS. Non-tree-like evolutionary processes can also produce conflicting genealogical histories. Examples include hybridization, introgression, and horizontal gene transfer, all of which involve genetic exchange between distinct evolutionary lineages. In such cases, different parts of the genome may trace back through different evolutionary pathways, making the overall history better represented by a phylogenetic network rather than a strictly branching tree.

# 3. Excercise
## Excercise 1

## Excercise 2

## Excercise 3

