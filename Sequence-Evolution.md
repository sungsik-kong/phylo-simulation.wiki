Provide a brief introduction to models of sequence evolution.

# From gene evolution to sequence evolution

Given a fixed species tree (representing a hypothesis about the population-level history), a standard methodology for simulating DNA sequence evolution involves a two-step model of evolution, in which gene trees are first generated (step 1), and then DNA sequence are generated for each gene tree.

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/two-step-model.png" width="500">
</div>

There are two operant parameters in this framework:
* $m:$ the number of underlying genes in the genome
* $k:$ the length of each gene, in base-pairs.

As a simplifying assumption, we assume all genes to have the same length $k$, and the genome to consist only of our $m$ genes. As such, the total data is $mk$.

# The Jukes-Cantor Model of Site Substitution

The simplest four-state model of DNA mutation is the **Jukes-Cantor model**, which assumes four nucleotide states $A,C,G,T$ which mutate between each other at equal rates.

Input: A Gene Tree

Output: A DNA nucleotide at leaf of the tree.

Constructively, a substitution model $\mathcal{L}$ can be thought of as a procedure that takes as input an $n$-leaf gene tree
$T$ with branch lengths $(t_{e})$ and leaves labeled $1,...,n$. A **probability transition matrix** $P_{e}$ is associated to each edge; $P_{e}$ is a $4\times 4$ matrix which depends on the branch length $t_{e}$ and the choice of model (see below). The process is initialized by by assigning a random nucleotide from ${A,C,G,T}$ to the root according to a pre-specified **root distribution** $\pi$. Then, propagating away from the root, mutations occur along edges in a manner governed by the transition matrices $P_{e}$. 

The output is a random vector $X=(X_1,...,X_n)$ of the nucleotides at the $n$ leaves of the tree. Putting together $k$ i.i.d.~copies of $X$, we obtain DNA sequences of length $k$ as in Figure X








We shall assume that each site mutates _independently_, so to generate a gene sequence of length $k$, we simply run the Jukes-Cantor Process  $k$ times independently, using the gene tree as input.

## Exercise 1

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/jukes-cantor-activity.png" width="500">
</div>


# References and further reading
For further reading, see [http://treethinkers.org/jukes-cantor-model-of-dna-substitution/](http://treethinkers.org/jukes-cantor-model-of-dna-substitution/)

Thomas H. Jukes and Charles R. Cantor, Evolution of protein molecules, Mammalian Protein Metabolism (1969) [DOI: 10.1016/B978-1-4832-3211-9.50009-7](https://doi.org/10.1016/B978-1-4832-3211-9.50009-7)