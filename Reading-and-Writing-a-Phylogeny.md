# 1. Reading a Phylogenetic Tree

Phylogenetics is the **study of evolutionary relationships**. Usually, we represent these relationships using phylogenetic trees. A _phylogenetic tree_ is a branching diagram that represents the inferred evolutionary relationships among a set of organisms, genes, species, languages, cultures, or other entities that change over time. Sometimes, _phylogenetic networks_ are used to capture complex evolutionary histories that cannot be adequately represented by trees, such as hybridization.

## Example Phylogenetic Tree
<img src="https://github.com/sungsik-kong/phylo-simulation/blob/087f817dabe8d320ef9bf70230cc3ef533708a9a/Figures/paabo-nature-2023.jpg?raw=true" width="500"> (Pääbo, 2003)

<!--
```text
   +---------- Orangutan
---|
   |   +------ Gorilla
   +---|
       |   +-- Human
       +---|
           +-- Chimpanzee
```
-->

This phylogenetic tree suggests that humans and chimpanzees share the most recent common ancestor and are therefore the most closely related among the four taxa shown. In this representation, evolutionary time flows from the **root** (on the bottom) toward the **leaves** (on the top), with branching events representing divergence of lineages through time. So, Gorilla diverged earlier from the lineage leading to humans and chimpanzees, while orangutan diverged even earlier, making it the most distantly related species in this tree.

### Basic Terminology

The **root** of a phylogenetic tree represents the common ancestor of all taxa shown in the tree. Evolutionary time is typically interpreted as flowing from the root toward the leaves.

The **leaves** (or **tips**) correspond to the observed taxa, such as present-day species, individuals, or genetic sequences. For example, “Human” and “Gorilla” would each appear as leaves in a phylogenetic tree.

An **internal node** represents an ancestral population or ancestral species from which descendant lineages diverged. It is also interpreted as a speciation event.

A **branch** (or an **edge**) is the connection between nodes in the tree and represents an evolutionary lineage. The **branch length** may represent different quantities depending on the analysis, such as evolutionary time, the amount of mutation, or genetic distance.


# 2. Writing a Phylogenetic Tree

Phylogenetic trees can also be viewed as computer science objects. Mathematically, they are graphs, while computationally they are recursive and hierarchical data structures. In practice, phylogenetic trees are often represented using adjacency lists, parent-child relationships, or node-edge object structures.

## The Newick Format

<div align="center">
<img src="https://raw.githubusercontent.com/sungsik-kong/phylo-simulation/13d8bbbb4a15693f70cbdcb410de00c596bae5e8/Figures/newick-2024.jpeg" width="600">
</div>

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

The Newick format uses a simple syntax to represent phylogenetic tree structure. Parentheses `()` define groups of related taxa, commas `,` separate sibling taxa or clades within a group, and a semicolon `;` marks the end of the tree description.

Branch lengths in the Newick format are specified using a colon `:` followed by a numerical value. For example,

```text
((Human:0.1,Chimpanzee:0.1):0.2,Gorilla:0.3);
```

indicates that the branches leading to Human and Chimpanzee each have length `0.1`, while the ancestral branch connecting their common ancestor has length `0.2`. The Gorilla branch has length `0.3`. Depending on the analysis, branch lengths may represent evolutionary time, amount of genetic change, or genetic distance.

## (Optional) Extended Newick

Standard phylogenetic trees assume strictly branching patterns of evolution. However, real biological evolution may also involve processes such as hybridization, introgression, and horizontal gene transfer. In these situations, evolutionary history is better represented using phylogenetic networks rather than strict trees.

One extension of the Newick format used for representing networks is the Extended Newick format. For example,

```text
((A,(B)#H1),(#H1,C));
```

contains the hybrid node `#H1`, which appears multiple times in the representation. Reusing the same node in different parts of the structure creates a network rather than a purely branching tree.

# 3. Exercises

## Exercise 1

Draw the tree:

```text
((A,B),C);
```

<details>
<summary><strong>See Answer</strong></summary>

```text
      +-- A
   +--|
   |  +-- B
---|
   +-- C
```

This tree indicates that A and B share a more recent
common ancestor with each other than either does with C.

</details>


## Exercise 2

Interpret:

```text
((Human,Chimpanzee),Gorilla);
```

<details>
<summary><strong>See Answer</strong></summary>

Humans and chimpanzees are the most closely related taxa
in the tree because they share the most recent common
ancestor. Gorilla diverged earlier from the lineage leading
to humans and chimpanzees.

</details>


