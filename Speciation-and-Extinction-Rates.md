Find linkage between species phylogenies with rates of speciation and extinction.

# The birth-death process

Speciation and extinction are modeled using birth-death process _N(t)_ which encodes the number of species (or "lineages") at alive at time _t_. This is a continuous time Markov process with two parameters:

* λ: birth rate (per lineage per unit of time)
* μ: death rate (per lineage per unit of time)

Under this model, if one begins with a single ancestral lineage (i.e., _N(0)=1_), there are two possible events that can occur: either the lineage goes extinct, or it speciates (i.e., splits into two daughter lineages). The time until the next event is an exponential random variable with rate _λ+μ_. When the event occurs, 

* The probability that it is a speciation is _λ/(λ+μ)_. 
* The probability that it is an extinction is _μ/(λ+μ)_. 

Supposing that the lineage speciates, the process begins anew, and is run simultaneously for each of the two daughter lineages. This procedure is continued until a stop criteria is reached: either (1) when a certain time has elapse, (2) when a certain number of species is reached, or (3) when all species have gone extinct.

For more details, see [1](#fn1). Here is a visual example of a tree being built using such a process:

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/birth-death-tree-b1.4-d.8.gif" width="500">
</div>

(In this figure, the simulation starts at the first speciation event, which is why the tree begins with two lineages rather than one.)

# References

<a id="fn1"></a>
[1] Luke J. Harmon, Phylogenetic Comparative Methods (2019). Chapter 10, https://lukejharmon.github.io/pcm/chapter10_birthdeath/#section-10.2-the-birth-death-model
