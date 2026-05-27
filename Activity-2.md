# Activity 2: Simulating DNA Sequences

 ## Goal

 In this activity, we will simulate and compare:
1. Simulate DNA sequences under Jukes-Cantor and K2P models
2. Explore how a model of DNA sequence evolution can be joined with models of gene evolution

---

# 1. Species Tree Simulation

## 1.1. Generating Multiple Sequence Alignments


For this activity, we will use Seq-Gen to run the Jukes-Cantor process on the
primate gene tree from Excercise 2. First, save the Newick tree as a file using
the following shell command:
  
```
echo "(((H:.052,C:.052):.107,G:.167):.052,O:.233);" > primate-gene.tree
```

We now use `primate-gene.tree` as the input. To simulate the Jukes-Cantor model,
we will run `seq-gen ` with the options `-mHKY -t1` (as the Jukes-Cantor model
is a special case of a more general model called HKY85). The following code
generates four aligned sequences of length 60.

```
seq-gen -mHKY -t1 -l60 primate-gene.tree > primate-gene.fasta
cat primate-gene.fasta
```



<details>
<summary><span style="color:#1f6feb;"><strong>Example output file</strong></span></summary>

<br>

```
>H
TGGTAGAGCCGCCAACACTGCAGCGTTCAGCCAACGGCGGAGTCGTTATGCCCTGAAAAG
>C
TCATAGAACCGCCAACACTGCAGCGTTCAGACGACGACGGAGTCGTAATCCTCTGATAAG
>G
CGGAAGAACCGCCAACACTGCAGCGTTCAGAAGACGGGGGATTCACTAGCCCGTAGACGG
>O
TGGAAGAGCCGCTACTACGGCACGGCTCAGATGTAGGGGGGGAGGTAAGCCAATGAAAGA
```

</details>

The file `primate-gene.fasta` is an example of a FASTA file, which is a format
for representing a multiple sequence alignment. Some notes

* Each of the fours sequences is
preceded by a line (e.g., with >H or >C), which identifies the sequence below
it.

* The sequences are represented by strings of A,C,G, and Ts. In this case, the
strings are of length 60, but for whole genomes, these may be many millions of
letters long, and are often broken up into lines of between 60-80 characters
each.

* For a full specification of the FASTA file format, see [https://blast.ncbi.nlm.nih.gov/doc/blast-topics/](https://blast.ncbi.nlm.nih.gov/doc/blast-topics/).

Generate a multiple sequence alignment with 500 base pairs for this gene tree.

<details>
<summary><span style="color:#1f6feb;"><strong>Code</strong></span></summary>

<br>

```
seq-gen -mHKY -t1 -l500 primate-gene.tree > primate-gene.fasta
cat primate-gene.fasta
```

</details>





## 1.2. Relaxing the Jukes-Cantor symmetry assumptions

The symmetry assumption of the Jukes Cantor model can be diagramed by [DIAGRAM]

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/juke-cantor-transition-diagram.png" width="500">
</div>

where $\mu>0$ the mutation rate per-site per unit time. Equivalently, we can represent this by the rate matrix

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/juke-cantor-transition-matrix.png" width="500">
</div>

<!--
```math
\begin{equation*}
  Q_{\rm JC}
  \begin{bmatrix}
    -\mu & \frac{\mu}{3} & \frac{\mu}{3} & \frac{\mu}{3}\\
    \frac{\mu}{3}& -\mu &  \frac{\mu}{3} & \frac{\mu}{3}\\
    \frac{\mu}{3}&  \frac{\mu}{3} &-\mu & \frac{\mu}{3}\\
    \frac{\mu}{3}&  \frac{\mu}{3} & \frac{\mu}{3}& -\mu
  \end{bmatrix}
\end{equation*}
```
-->

In this matrix, when
$i\neq j$, $q_{ij}$ is the rate of of transitioning from $i$ to $j$, for
$i,j\in \left\\{ \mathtt{A},\mathtt{C},\mathtt{G},\mathtt{T}\right\\}.$ Here,
$q_{ii}$ is chosen so that each row sums to 1.

The structure of this matrix therefore encodes the the symmetry assumption
that each state is equaly likely to mutate to any other state. This symmetry
is not realistic, due to the molecular structure of purines ($\mathtt{A}$ and
$\mathtt{T}$) and pyrimadines ($\mathtt{C}$ and $\mathtt{T}$). In particular,
purine-to-purine mutations and pyrimadine-to-pyrimadine mutations (called
"transitions") are more likely than mutations between purine-pyrimadine
("transversions"), [see baum and Smith chp 8; Hahn 2018].


In this activity, we will relax the Jukes-Cantor symmetry assumption by
considering a more realistic model called the K2P Model (Kimura 1980). This
model has rate matrix

```math
\begin{equation*}
  Q_{\rm K2P} =
  \begin{bmatrix}
   -(\kappa+2)& \kappa& 1&1 \\
   \kappa& -(\kappa+2)& 1&1 \\
   1& 1&-(\kappa+2) &\kappa \\
   1& 1& \kappa& -(\kappa+2)
  \end{bmatrix}
\end{equation*}
```

where $\kappa$ is relative rate parameter of transitions to transversions.

In Seq-Gen, we can generate data according to the K2P model by passing the
function `seq-gen` with the options `-mHKY -tκ`


# References and further readings

Matthew William Hahn. Molecular population genetics. Oxford University Press,
2018.

David A. Baum and Stacy D. Smith, Tree Thinking, W.H. Freeman and Company
(2013).
