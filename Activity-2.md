# Activity 2: Simulating DNA Sequences

## Goals

In this activity, we will
1. Simulate a DNA sequence alignments for a fixed tree using Seq-Gen under the
   Jukes-Cantor, K2P, and HKY models. showing how to generate a multiple
   sequence alignment
2. Generate multilocus datasets by combining gene-tree simulation with
   sequence simulation.
2. Use SeqKit and ape to inspect simulated alignments and explore some
   implications and extensions of the models presented here.

---

# 1. Species Tree Simulation

## 1.1. Generating a DNA Sequence for a Gene

For this activity, we will use Seq-Gen to run the Jukes-Cantor process on the
primate gene tree from Exercise 2. First, save the Newick tree as a file using
the following shell command:
  
```
echo "(((H:.052,C:.052):.107,G:.167):.052,O:.233);" > primate-gene.tree
```

We now use `primate-gene.tree` as the input. To simulate the Jukes-Cantor
model, we will run `seq-gen` with the options `-mHKY` (actually, the `-mHKY`
option specifies a more general model HKY85, for which the Jukes-Cantor model
is a special case; by not specifying the additional parameters of that model,
the defaults give the Jukes-Cantor model). The following code generates four
aligned sequences of length 60.

```
seq-gen -mHKY -l60 primate-gene.tree > primate-gene.fasta
cat primate-gene.fasta
```

<details>
<summary><span style="color:#1f6feb;"><strong>Example output file</strong></span></summary>

<br>

```
>H
GGCCTCTGGCGTATGGAGGGGCATGAGGCTATTCTGGTACGGCGCGTGCTTGTGGGAAAA
>C
GTCCTCTGGGGTAAGTAGGGGCATGAGGCTATTCTGGTACGGCGCGTACTTGTAGGAAAA
>G
GTCTACTGGCGTAAGTAGGGGCATGAGACTATGCTGGTGCTAGGCACGCTTGTACGAAAG
>O
GCCTACTCGCGTAAGTAGCAGTATGAGGCTATGCTTGTCCCAGGCATGAATGTACCAAAA
```

</details>

The file `primate-gene.fasta` is an example of a FASTA file, which is a format
for representing a multiple sequence alignment. Each of the fours sequences is
preceded by a line (e.g., with >H or >C), which identifies the sequence below
it. The sequences are represented by strings of A,C,G, and Ts. In this case,
the strings are of length 60, but for whole genomes, these may be many
millions of letters long, and are often broken up into lines of between 60-80
characters each. For a full specification of the FASTA file format, see
[https://blast.ncbi.nlm.nih.gov/doc/blast-topics/](https://blast.ncbi.nlm.nih.gov/doc/blast-topics/).

### Exercises

1. Generate a multiple sequence alignment with 500 base pairs for this gene tree.

   <details>
   <summary><span style="color:#1f6feb;"><strong>Code</strong></span></summary>

   <br>

   ```
   seq-gen -mHKY -l500 primate-gene.tree > primate-gene.fasta
   ```

   Inspecting the output file with `cat primate-gene.fasta` gives

   ```
   >H
   CTCTACCCTACGGCTGGCGGAGTGAGCCATCACTGGGTGAGTCATTTCGATGCAGGCTGACCCGACCCCTAT
   TCATTCGCCCTATTCTTCCATCCACTGCCGACCATTCCTTTGTTCAGTCTGGATTAACGAAGAGCATCGGGC
   GGCCACAAGTTGAACCGCTCCTATGCCTCTATATATAAAGAGGTATTTTCACAGTCTTGATCTAGTACGCTC
   CACAGCCCCTCCCAAGAAGAACTACGACTTGGACGAACCAGCCTACCTGCTTCCCGCTGGGCGGATGACACC
   CGGGGGAGTACGCTTCGTCGGTCTTCTGGTACGTCTGTACCTGTCAGAATTAAGTATACGGCTCTGCTGTTC
   CACATGGCACAGATTGTGGGAGTTTGGCCCTATTGGTGTCTTGCCAGATCCCTCTAGATACTATACTGGCGT
   CTCACTATCACGAAAGGCTCCAACTACGGTTCCGAACTCGCTCCCTAGTGAGAATTAACGCGACGTTC
   >C
   CTCTATCCTACGGCTTGCGGAGGGAGCCCTCACTGGGTGAGTCATTTCGATGCAGGCTGACCCGACCCCTAT
   TCATTCGCCCTTTTCTTCCATCCAGTGCCGACCATTTCTTTGTTCTGTCTGGATTAACGAAGAGCATCGGGC
   GGCCACAAGTTGAGCCGCTCCTATGCCACTATATATAAATAGGTAATTTCACAGTCTTCAACTAGGACGCCC
   GACATGCCTTCCCAAGAAGAACTAGGACTTGGACTTACCAGCCTACCCGCTTCCCGCAGGGCGGATGACACC
   CGGGGGAGTACGCTTCGTCGGTCTTCTGGTACGTCTGCACCTGTCATTATTAAGTATACGGCTATGCTGTTA
   CACATGGCACAGATTGTGGGAGTTTATCCCTATTGGTGTCTTGCCAGACCCCTCAAGAGACTTTACTGGCGT
   CTCACTACCACGAAAGGCTCCAACTACGGTTCCAAACTCGCTCCCTAGTGAGAATTAACGCGTCGTTG
   >G
   ATCTACCGTTCGACTGGCGGAGAGAGCCATCACTGGGGGTGCCATCTCGATGTAGGCTGACCTGACCCCTAA
   TCATTCATCCGCTACTTCCATCGACTGTCGACCGTTCCTTTTTGCAGTCAGGATCAACGAAGATCATCGGGC
   GTCCACAAGGGGTACCGCTCGTATGCCAGTGAATTTAAAGAGGTATTGTCATAATCTTTATCCGGGACTCTC
   CACACCCCCTTCCACGCCGAAAGAAGACTTGTACGTACAAACATAACAGCCTCCCGCAGCGGAAATGTCACT
   GGGGTTAGTACGATTCGTCGACTCTCTAGTACAACTGGACCTATCATTATTAAGTTAACTGCGATGCTGTTA
   CACCTGGCACAGATCGTGGGAATTTATCCCTATTGGTGTCCTGACAGAGCACGCTTGACACGTTACTGTCCT
   CTCTCTATCACTACCGGCTACAACTCCTGTGCCTAACTCCAGCCCAACTTAGAATTAAGGCAGCGGTT
   >O
   ATCTACCCTACGACGGGGGCAGTGAGAGATCACTTAGTGACTCATCTCTAGGTAGGCTGACGTGACTCCTAT
   TCATCCGGACTTTACTAGCGTCCATGGACGACCATTCCTCTTTTAGGGGAGGACCCACGAAGAGCATCGAAT
   GCCGACAATTTTAATCTCTCCGAGGCCAGTGTACTTAACGAGTTATTATCACAATCACCATCTGGAGCGCTC
   CACACCCCCTCTCACGAAGAAATAAGACTTTTCACGACCATCCCACCTGAGTCCCACAGCGAGGATGGCACG
   CAGGTTAGAACTCTTCCTCGTTAGTCTGTTACGGATGCCTATGTGATAGGACAGTCGACTACTTTGCTGTTC
   CACCTAGAACCGCTTGGCGGAAATTGACCATATTGTTCACTGGACAGAGCATTCTAGACACTTACCTGGCAT
   GTCACTATCACTAACGGCTACAACTCCGGTGCCAAATCTCCGGGCTATTGAGAGTTAACGCAGCGTGA

   ```

   </details>

2. We can scale all the branches of the gene tree my adding option `-s#`,
   where `#` is a number representing a scaling factor by which all branch
   lengths are multiplied. This is useful for simulating variable mutation
   rates. What patterns do you observe in your sequences when the scaling
   factor is very close to zero? When it is very large?


   <details>
   <summary><span style="color:#1f6feb;"><strong>Answer</strong></span></summary>

   <br> 

   Small scaling: `seq-gen -mHKY -s.01 -l60 primate-gene.tree` returns
   sequences that are highly correlated (or even identical):

   ```
   >H
   TCGCCACCCTATCCTTTCCCCACCACAGTATGGTAAGGTCAAATCTGCATACGGACTGAC
   >C
   TCGCCACCCTATCCTTTCCCCACCACAGTATGGTAAGGTCAAATCTGCATACGGACTGAC
   >G
   TCGCCACCCTATCCTTTCCCCACCACAGTATGGTAAGGTCAAATCTGCATACGGACTGAC
   >O
   TCGCCACCCTATCCTTTCCCCACCACAGTATGGTAAGGTCAAATCTGCATACGGACTGAC
   ```


   Large scaling: `seq-gen -mHKY -t1 -s10 -l60 primate-gene.tree` returns
   sequences that are nearly independent.

   ```
   >H
   CATTTTTACGAGACTTAGTTGCGCGACTGGGCAACCTTATCGACTTATCTGGGGCTGCAG
   >C
   CATAGCGCCGAGTCGCATGCGCCAGACAGGTTGTGGGAGACGAGTGTTCGTAGGAGCGAG
   >G
   CTCGATGTTGGGAACGCGCCATCAGCTACGTGGAAAACAGCATAATTGGGACTTGGCAGC
   >O
   CAAGTTCAGATTGATGTTGGGCGAGGTAGGCTTATTATTGCGGCCCTTGAGTTTAATCAA
   ```

   </details>



3. Adding the options `-op` or `-on` will change the format of the output to
   [PHYLIP](https://www.phylo.org/index.php/help/phylip) or
   [NEXUS](https://www.phylo.org/index.php/help/nexus) respectively. Try these
   options and see how the output changes.

   <details>
   <summary><span style="color:#1f6feb;"><strong>NEXUS Format</strong></span></summary>

   <br>


   To generate NEXUS file, run

   ```
   seq-gen -mHKY -l60 -on primate-gene.tree > primate-gene.nex
   cat primate-gene.nex
   ```

   gives

   ```
   #NEXUS
   [
   Generated by seq-gen Version 1.3.5

   Simulations of -1 taxa, 60 nucleotides
     for 1 tree(s) with 1 dataset(s) per tree

   Branch lengths assumed to be number of substitutions per site

   Rate homogeneity of sites.
   Model = HKY: Hasegawa, Kishino & Yano (1985)
     Rate of transitions and transversions equal:
     transition/transversion ratio = 0.5 (K=1)
     with nucleotide frequencies equal.

   Output format: NEXUS
   Writing all datasets to standard output
   ]

   Begin DATA;
       Dimensions NTAX=4 NCHAR=60;
       Format MISSING=? GAP=- DATATYPE=DNA;
       Matrix
   H AGCGCAGGAACGTCACACACAAATCGCTAAGCCGCGCCCGCTGGCTTTTTTATGTAGGTG
   C AGCGCAGGAACGTCACACACAAATCGCTAACCCGCGACCACTGGCTTTTTAATGTAGGTG
   G GGGGCCGGCACGTCACGCACAAATCGCAGAGCCGCGCCACCTGGATTTTTTCCGTAAGTG
   O TGGGCCGGCATGTCATGCCCCAATCCCTCAGGTGCGCCCCCTGGATTTGTTCCGTAGGTG
       ;
   END;

   ```
   
   </details>





   <details>
   <summary><span style="color:#1f6feb;"><strong>PHYLIP Format</strong></span></summary>

   <br>

   To generate PHYLIP file format, run

   ```
   seq-gen -mHKY -l60 -op primate-gene.tree > primate-gene.phy
   cat primate-gene.phy
   ```

   gives

   ```
    4 60
   H         TGGTATGCACTTTAACGGCAAGACATTCTACGAGGTTCGTCTTACAGTAGTGGGTGAATG
   C         TGGTATGCACTTTAACGGAAAGACATTCTACGAGGTACGTCTGACAGTAGTGGGTGCATG
   G         TGGTAGGCACGTTAACGGATAGATATTCTGCGAGGAACGTCTGACAGGAGTGGGGGAACC
   O         TGGTATTCACCTTCTCAGAAAGACTGTCGGCGGGGGATGGCTGACAGCAGGTGCGGATTG

   ```

   </details>



## 1.2 Generating a Multilocus Dataset

### Two gene dataset

In this activity, we will generate a synthetic genome consisting of $m$ genes,
each having length $k$ bp. We begin by generating two gene trees.

```
ms 4 2 -T -I 4 1 1 1 1 -ej 1 4 3 -ej 2 3 2 -ej 4 2 1 | grep "^(" > two-gene-trees.trees
```

We can then inspect the files using

```
cat two-gene-trees.trees
```

<details>
<summary><span style="color:#1f6feb;"><strong>Sample output</strong></span></summary>

<br>

```
(1:4.980,(2:2.286,(3:1.909,4:1.909):0.377):2.693);
(1:5.261,(2:3.848,(3:1.008,4:1.008):2.840):1.413);
```

</details>

The following code will output two FASTA files, one for each of the two genes.

`seq-gen -mHKY -l144 -of "two-gene-trees.trees" -y "primate-gene"`

Observe that the output tells us that two trees were generated:

```
Simulations of 4 taxa, 144 nucleotides
  for 2 tree(s) with 1 dataset(s) per tree
```

The two output files are named `primate-gene_1.fasta` and
`primate-gene_2.fasta`.

<details>
<summary><span style="color:#1f6feb;"><strong>Sample output</strong></span></summary>

<br>

The content of the two files will look something like this:

```
>1
CTTTACGTGACGGCGTCCCTACTCGCCCGGACCATGCTCTTACTGTTCAGAAGATTCGAATTGATCAATGTT
AGCAGCGCCTTTAATGACGTAAAGGCACGGCTTTCACAACTTACAAGCATTGGAAACCCTCTTCAGTCTCAG
>2
AAAGAAAGTGGCGTGGACAAGGTTAAAGTCAGTTCGCTAAAAGTGGCGCCGGGCTCTCAGATACGTATAGAC
TCTTCCCACCCGTAGGGATGCATTATCGCCCTGTATTCGATCTAAAACAGCTTTGTCTTCACTAATATATTG
>3
CCGTCTCGCCTCATTCCCGGTCTCATAAGTGACGACGCTCGCCGGGGGCAAATCCTATGGAGGTCATCAGTC
AGATCCGCCTGTGGTGGGCATGATGCGAGGAAACCCCGACGTTGTGCCGGAAACAAGAACCATCGCTCCACA
>4
CGCGCACGTCCCCTTTCATAGTTAATGAACCCATGGGAGAGAGCGGCCCCACGAGTATACTAAACGGTGCTT
GTTCGCATGATGACCCGATACGACGTAACGTCTCCAGAGCTTCCGTTTTGGCCTTACCGTAGGCCCGCTATC
```

and 

```
>1
CAGTCCTACTAACTGTCGTGCTTGTTTACCAAGGTGAATATAGTTCCCACTATTCTGAATCTTATAGGTACG
TCTTGTAACGAGATGATCGGTTATGTCAGGTCCGCCCACTGTGATGGTTTACCTTGAACTCAATGCCGCAGG
>2
AGACACAAGCGTTTCTAGCTTCCTATGTCGACGATCGAATAACATAATCTTTGGCGCGGCTAGTATTTTAAC
GTTGGTGGACATACGGAATAATCATGCTCGGTAGACTTTCAATCTGAATGAACTGAATACGAGCCGGATGCC
>3
AGAGTTTCGGTTTTGAAAGAGTCAGCAAGAAACGCATTAGTTTGAGTTTGGCTATAGCTACACGAATGAGGG
GAATTCTATTTGCTTGGATCTTGCCACAACCATAAACTTGAGCAGGATTCGCATAAAGCGGCGGGTCGCTCT
>4
GGTCCGGAGATTGACATCTGTTTCAAGTGGCGAGGCGATCACCCGCACACACTGCTATAACTCAATAACGTC
GTGGGGCGACAGGGGGTGTCGAAAGAAGAACATCGGTTACACTTAATGACGTCGTGAATAGGAAGTGCTTGG
```

</details>


Next, we concatenate the two FASTA files `primate-gene_1.fasta` and
`primate-gene_1.fasta` together into a single FASTA file using the software
SeqKit, which has a function `concat` designed for this purpose.

```
seqkit concat primate-gene_1.fasta primate-gene_2.fasta --out-file primate-gene.fasta
```

Alternatively, we could run the following, which uses shell expansion:

```
seqkit concat primate-gene_*.fasta --out-file primate-combined.fasta
```

This writes the output to the file `primate-combined.fasta`. Note that the
order of the taxa has been rearranged, but this is harmless.


### Thousand gene dataset

Next, we will generate a larger alignment consisting of $m=1000$ genes, each
with $k=500$ base pairs. We will assume the true species tree is

```
(1:1,(2:.5,(3:.25,4:.25):.25):.5);
```

It will be helpful to inspect this tree now for later comparison. We can plot
it in R using

```
speciesTree = read.tree(text ="(1:1,(2:.5,(3:.25,4:.25):.25):.5);")
plot(speciesTree, cex=2)
edgelabels(speciesTree$edge.length, cex=2)

```

<details>
<summary><span style="color:#1f6feb;"><strong>See species tree</strong></span></summary>

<br>

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/multi-locus-tree.png" width="500">
</div>

</details>

The following shell code will generate a our larger multisequence alignment.
First, it will use the multispecies coalescent to generate $m=1000$ gene trees
from the species tree, and then it will use the Jukes Cantor model to generate
a sequence of length 500 base pairs for each gene tree. It will then combine
the gene sequences into a larger dataset, `primate-combined-msa.fasta`. The
output will all be stored in the directory `primate-genes/`.

```
mkdir -p primate-genes
ms 4 1000 -T -I 4 1 1 1 1 -ej 0.25 4 3  -ej 0.5 3 2  -ej 1.0 2 1 | grep "^(" > thousand-gene-trees.trees
seq-gen -mHKY -l500 -s1 -of "thousand-gene-trees.trees" -y "primate-genes/gene"
cd primate-genes
seqkit concat gene_*.fasta --out-file primate-combined-msa.fasta
```

we can view basic summary statistics about the combined dataset with 

```
seqkit stats primate-combined-msa.fasta
```

<details>
<summary><span style="color:#1f6feb;"><strong>Sample output</strong></span></summary>

<br>

```
file                        format  type  num_seqs    sum_len  min_len  avg_len  max_len
primate-combined-msa.fasta  FASTA   DNA          4  2,000,000  500,000  500,000  500,000
```

</details>


We can also view the sequence IDs using the command

```
seqkit seq --name primate-combined-msa.fasta
```

or the command 

```
cat primate-combined-msa.fasta | grep ">"
```

This is useful for very large FASTA files, where visual inspection may not be feasible.

<details>
<summary><span style="color:#1f6feb;"><strong>Sample output</strong></span></summary>

<br>

3
2
1
4

</details>


In R, we can use the package `ape` to read additional data from the alignment
`primate-combined-msa.fasta`.

First, we load the alignment using the command `read.dna()`, and inspecting
the output shows the alignment length, IDs, and nucleotide base composition of
the dataset:

```
# library(ape)
# setwd("PATH/primate-genes")
M <- read.dna("primate-combined-msa.fasta", format = "fasta")
M
```

<details>
<summary><span style="color:#1f6feb;"><strong>Sample output</strong></span></summary>

<br>

```
4 DNA sequences in binary format stored in a matrix.

All sequences of same length: 500000 

Labels:
2
1
4
3

Base composition:
   a    c    g    t 
0.25 0.25 0.25 0.25 
(Total: 2 Mb)
```

</details>

More precise base composition in the dataset can be obtained using
`base.freq(M)`, and running this, we see that the frequencies of $\texttt{A},
\texttt{C}, \texttt{G},$ and $\texttt{T}$ are not all exactly .25, just very
close:

<details>
<summary><span style="color:#1f6feb;"><strong>Sample output</strong></span></summary>

<br>

```
        a         c         g         t 
0.2497295 0.2503420 0.2500945 0.2498340 
```

</details>

TODO:
* Computing site pattern frequencies


### Exercises

1. Use the R function `dist.dna` (from the ape library) to estimate pairwise
   distances between the four speices 1,2,3, and 4. Compare the estimated
   branch lengths with those of the species tree. (Here, evolutionary distance
   is measured in expected number of mutations per site).

   <details>
   <summary><span style="color:#1f6feb;"><strong>Show answer</strong></span></summary>

   <br>

   The command
   
   ```
   dist.dna(M, model="JC69")
   ```
   
   returns a distance matrix like this:

   ```
            2        1        4
   1 2.590000                  
   4 1.615641 2.653829         
   3 1.628510 2.681735 1.137024

   </details>
   ```

   The estimated pairwise distances are longer than the distances on the species
   tree. For example, one the species tree, the distance between species 1 and 2
   is 2, but our estimated distance is 2.45.

   </details>

2. Generate an MSA with 500,000 sites by running the Jukes Cantor process
   directly on the species tree `(1:1,(2:.5,(3:.25,4:.25):.25):.5);` (i.e.,
   **without** generating gene trees). Estimate distances again, and compare
   your results with the answer to the previous problem. 
   
   
  <details>
  <summary><span style="color:#1f6feb;"><strong>Show answer</strong></span></summary>

  <br>

   Run the following shell code from `primate-genes/`
   
   ```
   echo "(1:1,(2:.5,(3:.25,4:.25):.25):.5);" > speciesTree.tree
   seq-gen -mHKY -l500000 -s1 -of "speciesTree.tree" -y "no-ILS-msa"   
   ```
   
   This will return a single fasta file containing four aligned sequences of
   500,000bp each, generated using the Jukes-Cantor model. (To check, run
   `seqkit stats no-ILS-msa_1.fasta`).

   Switching to R (in the same directory `primate-genes/`), run
   
   ```
   M1 <- read.dna("no-ILS-msa_1.fasta", format = "fasta")
   dist.dna(M1, model = "JC69")
   ```
   
   This returns
   
   ```
             1         2         3
   2 2.0002964                    
   3 2.0134847 1.0006371          
   4 2.0027769 1.0014880 0.4992852

   ```
   
   The branch length estimates now closely match the branch lengths of the
   original species tree.


  </details>   
   
3. What explains the discrepancy between the distance estimates in the
   previous two problems?
   
   <details>
   <summary><span style="color:#1f6feb;"><strong>Show answer</strong></span></summary>

   <br>
   
   The overestimation of distances occurs when gene trees are incorporated
   into the model. This is because divergence times on the gene tree are
   always at least as old as the divergence times of the species tree.
   
   For example, the divergence time of species A and B is when the two
   populations split. But if you sample one gene from each of the descendant
   species, the two gene copies do not coalesce exactly at the speices split.
   Instead, they enter the ancestral population and then have to wait
   additional time before coalesceing.

   </details>

4. In the above section, we assumed that all genes evolve at the same rate
   (i.e., that their mutation rates are equal). We can relax this assumpion by
   using the scaling factor option `-s`. Generate a multisequence alignment in
   which each gene is scaled by an independent gamma-distributed random
   variable with shape and rate parameters both equal to 2.
   
   ```
   rgamma(1, shape = 2, rate = 2)
   ```
   
5. So far we have assumed that all genes have the same length, $k$. Let's
   relax this assumption. Generate an alignment with $m=1000$ genes whose
   lengths (in bp) are approximately normally distributed with mean 500 and
   standard deviation 50 (e.g., for each gene, `k = round(rnorm(1, mean=500,
   sd=1),0)`).
   
   
   <details>
   <summary><span style="color:#1f6feb;"><strong>Hints</strong></span></summary>

   <br>

   You can concatenate the genes with SeqKit, or alternatively, with the
   python script [AMAS.py](https://github.com/marekborowiec/AMAS/), using a
   command like this:
   
   ```
   AMAS.py concat -i gene_*.fasta -f fasta -d dna -p partitions.txt -t output-file.fasta
   ```
   
   (This has the advantage over SeqKit of producing a parition file, which
   tells you where each gene starts and ends, which SeqKit does not support).

   </details>
   



## 1.3. Relaxing the Jukes-Cantor symmetry assumptions: The K2P Substitution Model


The symmetry assumption of the Jukes Cantor model can be described by the
following diagram, which shows all the ways that the nucleotidtes can mutate:

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/juke-cantor-transition-diagram.png" width="500">
</div>

where $\mu>0$ the mutation rate per-site per unit time. Equivalently, we can
represent this by the **rate matrix**

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/JC-rate-matrix.png" width="500">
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

In this matrix, $q_{ij}$, $i\neq j$, is the rate of of transitioning from $i$
 to $j$, for $i,j\in \left\\{
 \mathtt{A},\mathtt{C},\mathtt{G},\mathtt{T}\right\\}.$ Here, $q_{ii}$ is
 chosen so that each row sums to 1.

The structure of this matrix therefore encodes the the symmetry assumption
that each state is equaly likely to mutate to any other state. This symmetry
is not realistic, due to the molecular structure of purines ($\mathtt{A}$ and
$\mathtt{T}$) and pyrimadines ($\mathtt{C}$ and $\mathtt{T}$). In particular,
purine-to-purine mutations and pyrimadine-to-pyrimadine mutations (called
"transitions") are more likely than mutations between purine-pyrimadine
("transversions"), [see Baum and Smith chp 8; Hahn 2018].


In this activity, we will relax the Jukes-Cantor symmetry assumption by
considering a more realistic model called the K2P Model (Kimura 1980). This
model has rate matrix

```math
\begin{equation*}
  Q_{\rm K2P} =
  \begin{bmatrix}
   -(\kappa+2)& 1& \kappa& 1 \\
   1& -(\kappa+2)& 1&\kappa \\
   \kappa& 1&-(\kappa+2) &1 \\
   1&  \kappa& 1&-(\kappa+2)
  \end{bmatrix}
\end{equation*}
```

where $\kappa$ is relative rate parameter of transitions to transversions.
(When $\kappa=2$, the rate of transitions and transversions is equal, so
$\kappa>2$ is the biologically more realistic case).

In Seq-Gen, we can generate data according to the K2P model by passing the
function `seq-gen` with the options `-mHKY -t#`, where `#` is a number. 

**Caution:** The number supplied in `-t#` is not $\kappa$, but rather the
transition/transversion ratio, which is $\kappa/2$ (so supplying $0.5$ returns
results in the Jukes-Cantor model).


## Relaxing equal frequencies assumption: The HKY Substitution Model

# References and further readings

Matthew William Hahn. Molecular population genetics. Oxford University Press,
2018.

David A. Baum and Stacy D. Smith, Tree Thinking, W.H. Freeman and Company
(2013).
