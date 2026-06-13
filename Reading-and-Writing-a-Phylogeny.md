# 1. Reading a Phylogenetic Tree

Phylogenetics is the **study of evolutionary relationships**. Usually, we represent these relationships using phylogenetic trees. A _phylogenetic tree_ is a branching diagram that represents the inferred evolutionary relationships among a set of organisms, genes, species, languages, cultures, or other entities that change over time. Sometimes, _phylogenetic networks_ are used to capture complex evolutionary histories that cannot be adequately represented by trees, such as hybridization.

## Example Phylogenetic Tree
<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/64a579a11f1cdf0c4904af61e7e2bd8a7405020c/Figures/great-apes-tree.png?raw=true" width="500">
</div>

Above phylogenetic tree suggests that humans and the chimpanzees share the most recent common ancestor and are therefore the most closely related among the four species shown in the tree. In this example, evolutionary time flows from the bottom toward the top, with branching events representing divergence of lineages (i.e., speciation) through time. So, Gorilla diverged earlier from the lineage leading to humans and chimpanzees, while orangutan diverged even earlier, making it the most distantly related species in this tree.

### Basic Terminology

The **root** of a phylogenetic tree represents the common ancestor of all taxa shown in the tree. Evolutionary time is typically interpreted as flowing from the root toward the leaves.

The **leaves** (or **tips**) correspond to the observed taxa, such as present-day species, individuals, or genetic sequences. For example, “Human” and “Gorilla” would each appear as leaves in a phylogenetic tree.

An **internal node** represents an ancestral population or ancestral species from which descendant lineages diverged. It is also interpreted as a speciation event.

A **branch** (or an **edge**) is the connection between nodes in the tree and represents an evolutionary lineage. The **branch length** may represent different quantities depending on the analysis, such as evolutionary time, the amount of mutation, or genetic distance.


# 2. Writing a Phylogenetic Tree

## The Newick Format

<img src="https://github.com/sungsik-kong/phylo-simulation/blob/554adbe5de8b349a7e952a9a97bffe851c4d23a6/Figures/newick.jpg" width="600">

Phylogenetic trees can also be viewed as computer science objects. Mathematically, they are graphs, while computationally they are recursive and hierarchical data structures. In practice, phylogenetic trees are often represented using adjacency lists, parent-child relationships, or node-edge object structures.

One of the most common ways to store and exchange phylogenetic trees is the **Newick format**, a compact text-based representation of tree structure. Interestingly, the format was developed during meetings of evolutionary biologists at a seafood restaurant called the Newick's Lobster House in Dover, New Hampshire, which inspired the name “Newick.” In the Newick format, parentheses indicate grouping relationships among taxa. For example,

```text
(((Human,Chimpanzee),Gorilla),Orangutan);
```

represents a tree in which humans and chimpanzees share a more recent common ancestor with each other than either does with gorillas. This corresponds to the following tree structure:

```text
   +---------- Orangutan
---|
   |   +------ Gorilla
   +---|
       |   +-- Human
       +---|
           +-- Chimpanzee
```
The Newick format uses a simple syntax to represent phylogenetic tree structure. Parentheses `()` define groups of related taxa, commas `,` separate sibling taxa or clades within a group, and a semicolon `;` marks the end of the tree description.

Branch lengths in the Newick format are specified using a colon `:` followed by a numerical value. For example,

```text
(Orangutan:4.0,(Gorilla:2.0,(Human:1.0,Chimpanzee:1.0):1.0):2.0);
```

indicates that the branches leading to Human and Chimpanzee each have length `1.0`, while the ancestral branch connecting their common ancestor has length `1.0`. The Gorilla branch has length `2.0`, and the Orangutan branch has length `4.0`. The deeper ancestral branch connecting the Human–Chimpanzee–Gorilla clade to Orangutan has length `2.0`. Depending on the analysis, branch lengths may represent evolutionary time, amount of genetic change, or genetic distance.

An **ultrametric** tree is a phylogenetic tree in which all leaves are the same distance from the root. In other words, every lineage has evolved for the same total amount of time from the common ancestor to the present. Sometimes a tree may not be ultrametric. This can happen when leaves are sampled at different points in time, as in datasets that include fossils or viruses sampled in different years.

For example:

```text
   +---- Fossil A
---|
   |   +------ Gorilla
   +---|
       |   +-- Human
       +---|
           +- Fossil B
```
In this case, the leaves do not all end at the same time point. Therefore, the tree is non-ultrametric, and the branch lengths from the root to each leaf may be different.

The corresponding Newick string might look something like this:
```text
((Fossil_A:1.0,(Gorilla:3.0,(Human:1.0,Fossil_B:0.5):1.0):1.0):1.0);
```
Here, different terminal branches have different lengths because the sampled taxa do not all represent the same time point.

## (Optional) Extended Newick

Standard phylogenetic trees assume strictly branching patterns of evolution. However, real biological evolution may also involve processes such as hybridization, introgression, and horizontal gene transfer. In these situations, evolutionary history is better represented using phylogenetic networks rather than strict trees.

One extension of the Newick format used for representing networks is the Extended Newick format. For example,

```text
((A,(B)#H1),(#H1,C));
```

contains the hybrid node `#H1`, which appears multiple times in the representation. Reusing the same node in different parts of the structure creates a network rather than a purely branching tree. See [[1](#fn1)] for more information.

# 3. Exercises

## Exercise 1

Write the following phylogenetic tree composed of four chicken pieces in Newick format, including branch lengths.

<img src="https://raw.githubusercontent.com/sungsik-kong/phylo-simulation/043b2184eb79df6ca99d29ef98830916d10dd4d4/Figures/chicken-tree.png" width="600">

<details>
<summary><strong>See Answer</strong></summary>

<pre>
(hot_wings:3.7,(chicken_bites:1.09,(chicken_strips:2.2,drumstick:0.34):0.52):0.48);
</pre>

This phylogenetic tree suggests that chicken strips and drumsticks are the most closely related items, as they share the most recent common ancestor. Chicken bites are more closely related to the chicken strips–drumstick group than to hot wings. Hot wings diverged earliest from the other chicken products and are therefore the most distantly related item in this tree.

This phylogenetic tree is also **non-ultrametric**, meaning that the leaves are not all the same distance from the root. For example, the path from the root to hot wings is much longer than the path to drumstick. 

</details>


## Exercise 2

Draw the following five-taxon phylogenetic tree and answer the following three questions:

```text
(((Cat:0.8,Dog:0.8):0.6,(Horse:1.0,Cow:1.0):0.4):0.7,Chicken:2.1);
```

1. Which taxon diverged earliest?
2. What is the branch length connecting the Cat–Dog ancestor to the most recent common ancestor of Cat, Dog, Horse, and Cow?
3. What is the total root-to-leaf distance for Cat?

<details>
<summary><strong>See Answer</strong></summary>

1. The taxon that diverged earliest is `Chicken`, because it branches off first from the rest of the taxa.

2. The branch length connecting the Cat–Dog ancestor to the most recent common ancestor of Cat, Dog, Horse, and Cow is:

```text
0.6
```

3. The total root-to-leaf distance for Cat is:

```text
0.8 + 0.6 + 0.7 = 2.1
```

Therefore, the total root-to-leaf distance for Cat is `2.1`.

</details>


# References 

<a id="fn1"></a>
[1] Gabriel Cardona, Francesc Rosselló, and Gabriel Valiente, It is time for a standard representation of phylogenetic networks, BMC Bioinformatics 9(1):532 (2008). [DOI: 10.1186/1471-2105-9-532](https://doi.org/10.1186/1471-2105-9-532)
