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

The simplest four-state model of DNA mutation is the **Jukes-Cantor model**, which assumes four nucleotide states $\left\{A,C,G,T\right\}$ which mutate between each
other at equal rates.

Constructively, a substitution model $\mathcal{L}$ can
be thought of as a procedure that takes as input an $n$-leaf phylogenetic tree
$\mathcal{T}$ with branch lengths $(t_{e})_{e\in E}$ and leaves labeled
$1,\ldots,n$. The leaves represent extant taxa and the tree itself their
evolutionary history. Starting at the root of the tree, one randomly assigns a
nucleotide state from the state space $\left\{A,C,G,T\right\}$. Then,
propagating away from the root, mutations occur along edges according to
transition matrices $P^{e}$ which depend on the branch length $t_{e}$ and
choice of model. The output is a random vector $X=(X_{1},\ldots,X_{n})^{\top}$
of the nucleotides at the leaves of the tree. Putting together $k$
i.i.d.~copies of $X$, we obtain DNA sequences of length $k$ as in
\Cref{fig:tree-to-msa}.



Input: A Gene Tree

Output: A DNA nucleotide at leaf of the tree.






We shall assume that each site mutates _independently_, so to generate a gene sequence of length $k$, we simply run the Jukes-Cantor Process  $k$ times independently, using the gene tree as input.

## Exercise 1

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/jukes-cantor-activity.png" width="500">
</div>


# References and further reading
For further reading, see [http://treethinkers.org/jukes-cantor-model-of-dna-substitution/](http://treethinkers.org/jukes-cantor-model-of-dna-substitution/)

Thomas H. Jukes and Charles R. Cantor, Evolution of protein molecules, Mammalian Protein Metabolism (1969) [DOI: 10.1016/B978-1-4832-3211-9.50009-7](https://doi.org/10.1016/B978-1-4832-3211-9.50009-7)