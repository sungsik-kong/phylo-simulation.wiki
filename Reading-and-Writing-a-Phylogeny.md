# 1. Reading a Phylogenetic Tree

Phylogenetics is the **study of evolutionary relationships**. Usually, we represent these relationships using phylogenetic trees. A _phylogenetic tree_ is a branching diagram that represents the inferred evolutionary relationships among a set of organisms, genes, species, languages, cultures, or other entities that change over time. Sometimes, _phylogenetic networks_ are used to capture complex evolutionary histories that cannot be adequately represented by trees, such as hybridization.

## Example Phylogenetic Tree

```text
   +---------- Orangutan
---|
   |   +------ Gorilla
   +---|
       |   +-- Human
       +---|
           +-- Chimpanzee
```

This phylogenetic tree suggests that humans and chimpanzees share the most recent common ancestor and are therefore the most closely related among the four taxa shown. In this representation, evolutionary time flows from the **root** (on the left) toward the **leaves** (on the right), with branching events representing divergence of lineages through time. So, Gorilla diverged earlier from the lineage leading to humans and chimpanzees, while orangutan diverged even earlier, making it the most distantly related species in this tree.

### Basic Terminology

The **root** of a phylogenetic tree represents the common ancestor of all taxa shown in the tree. Evolutionary time is typically interpreted as flowing from the root toward the leaves.

The **leaves** (or **tips**) correspond to the observed taxa, such as present-day species, individuals, or genetic sequences. For example, “Human” and “Gorilla” would each appear as leaves in a phylogenetic tree.

An **internal node** represents an ancestral population or ancestral species from which descendant lineages diverged. It is also interpreted as a speciation event.

A **branch** (or an **edge**) is the connection between nodes in the tree and represents an evolutionary lineage. The **branch length** may represent different quantities depending on the analysis, such as evolutionary time, the amount of mutation, or genetic distance.


# 2. Writing a Phylogenetic Tree

Phylogenetic trees can also be viewed as computer science objects. Mathematically, they are graphs, while computationally they are recursive and hierarchical data structures. In practice, phylogenetic trees are often represented using adjacency lists, parent-child relationships, or node-edge object structures.

One of the most common ways to store and exchange phylogenetic trees is the **Newick format**, a compact text-based representation of tree structure. In the Newick format, parentheses indicate grouping relationships among taxa. For example,

```text
((Human,Chimpanzee),Gorilla);
```

represents a tree in which humans and chimpanzees share a more recent common ancestor with each other than either does with gorillas. This corresponds to the following tree structure:

```text
        +-- Human
    +---|
    |   +-- Chimpanzee
----|
    +------ Gorilla
```
---

# 6. Newick Syntax

## Parentheses `()`

Define groups.

## Commas `,`

Separate siblings.

## Semicolon `;`

Ends the tree.

---

# 7. Branch Lengths

Example:

```text
((Human:0.1,Chimpanzee:0.1):0.2,Gorilla:0.3);
```

Interpretation:

- Human branch = 0.1
- Chimpanzee branch = 0.1
- Ancestor branch = 0.2

# Quick Exercises

## Exercise 1

Draw the tree:

```text
((A,B),C);
```

---

## Exercise 2

Interpret:

```text
((Human,Chimpanzee),Gorilla);
```



# 8. (Optional) Extended Newick

Standard trees assume strictly branching evolution.

But biology may involve:

- hybridization
- introgression
- horizontal gene transfer

This requires phylogenetic networks.

```text
((A,(B)#H1),(#H1,C));
```

`#H1` is a hybrid node reused multiple times.

This creates a network instead of a strict tree.

