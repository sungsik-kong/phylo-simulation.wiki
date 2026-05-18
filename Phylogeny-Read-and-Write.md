# 1. What is Phylogenetics?

Phylogenetics is the study of evolutionary relationships. Usually, we represent these relationships using phylogenetic trees. A phylogenetic tree is a branching diagram that represents the inferred evolutionary relationships among a set of organisms, genes, species, languages, cultures, or other entities that change over time.

- trees
- networks

Examples of entities:

- species
- genes
- viruses
- languages
- cultures

---

# 2. Example Phylogenetic Tree

```text
   ┌────────── Orangutan
───┤
   │   ┌────── Gorilla
   └───┤
       │   ┌── Human
       └───┤
           └── Chimpanzee
```

Interpretation:

- Human and chimpanzee are closely related
- Gorilla diverged earlier
- Orangutan diverged even earlier

---

# 3. Basic Terminology

## Root

The ancestor of all taxa in the tree.

## Leaf / Tip

Observed species or sequences.

Examples:

- Human
- Gorilla

## Internal Node

Represents ancestral populations/species.

## Edge / Branch

Connection between nodes.

## Branch Length

May represent:

- evolutionary time
- mutation amount
- genetic distance

---

# 4. Trees as Computer Science Objects

Phylogenetic trees are basically:

- graphs
- recursive structures
- hierarchical data structures

Common representations:

- adjacency lists
- parent-child structures
- node-edge objects

---

# 5. Newick Format

The standard text format for phylogenetic trees.

Example:

```text
((Human,Chimpanzee),Gorilla);
```

Equivalent tree:

```text
        ┌── Human
    ┌───┤
    │   └── Chimpanzee
────┤
    └── Gorilla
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

