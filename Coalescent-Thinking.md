# Coalescent Thinking

## From Species Trees to Gene Trees
A species tree represents the evolutionary history of species. However, genes within those species also have their own evolutionary histories, known as **gene trees**. Importantly, gene trees do not always match the species tree, and the coalescent process helps explain why these differences occur.

In coalescent theory, we often think backward in time. Rather than asking how species split into descendant species, we instead ask where present-day gene copies originated. As genetic lineages are traced backward through ancestral populations, they eventually merge into common ancestors. This merging process is called **coalescence**.

For example, consider the following species tree:

```text
((Human,Chimpanzee),Gorilla);
```

One might expect genes to follow the same evolutionary history:

```text
((Human,Chimpanzee),Gorilla);
```

However, another gene may instead produce a different gene tree, such as:

```text
((Human,Gorilla),Chimpanzee);
```

or

```text
((Chimpanzee,Gorilla),Human);
```

These differences occur because ancestral populations may simultaneously contain multiple genetic lineages, and the genealogical history of a particular gene is influenced by random ancestry patterns.

## Gene tree-Species tree conflict

When gene trees differ from the species tree due to these stochastic ancestral processes, the phenomenon is called **Incomplete Lineage Sorting (ILS)**. ILS is especially common when speciation events occur rapidly in succession, leaving little time for genetic lineages to coalesce within ancestral populations before additional speciation events occur.

This has important implications for phylogenetic inference. Different genes may support different evolutionary histories, meaning that a single gene tree is often insufficient for accurately reconstructing species relationships. As a result, modern phylogenetics increasingly relies on genome-scale datasets and statistical models that jointly consider species trees, gene trees, and coalescent processes.

## Excercise
