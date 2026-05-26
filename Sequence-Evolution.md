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

The simplest four-state model of DNA mutation is the **Jukes-Cantor model**, which assumes that there are four nucleotides which mutate between each other at equal rates.


<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/jukes-cantor-activity.png" width="500">
</div>


# References and further reading
For further reading, see [http://treethinkers.org/jukes-cantor-model-of-dna-substitution/](http://treethinkers.org/jukes-cantor-model-of-dna-substitution/)

