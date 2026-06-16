Find linkage between species phylogenies with rates of speciation and extinction.

# The birth-death process

Speciation and extinction are modeled using birth-death process $N(t)$ which encodes the number of species (or "lineages") at alive at time $t$. This is a continuous time Markov process with two parameters:

* $\lambda:$ birth rate (per lineage per unit of time)
* $\mu:$ death rate (per lineage per unit of time)

Under this model, if one begins with a single ancestral lineage (i.e., $N(0)=1$), there are two possible events that can occur: either the lineage goes extinct, or it speciates (i.e., splits into two daughter lineages). The time until the next event is an exponential random variable with rate _λ+μ_. When the event occurs, 

* the probability that it is a speciation is $\frac{\lambda}{\lambda+\mu}$;
* the probability that it is an extinction is $\frac{\mu}{\lambda+\mu}$.

Supposing that the lineage speciates, the process begins anew, and is run simultaneously for each of the two daughter lineages. This procedure is continued until a stop criteria is reached: either (1) when a certain time has elapsed, (2) when a certain number of species is reached, or (3) when all species have gone extinct.

For more details, see [1](#fn1). Here is a visual example of a tree being built using such a process:

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/birth-death-tree-b1.4-d.8.gif" width="500">
</div>

(In this figure, the simulation starts at the first speciation event, which is why the tree begins with two lineages rather than one.)

## Connection to exponential growth models

We may reparameterize the birth-death process using the following two parameters:

* $r = \lambda + \mu$  (the diversification parameter)
* $\epsilon = \mu/\lambda$   (the relative extinction rate) 

Then the expected number of lineages at time $t$ is $$E(t) = N(0)e^{rt}$$ (see [2](#fn2).)

Thus, on average, we expect the number of lineages to grow exponentially if $r>0$. Conversely, if $r<0$, the number of species will, on average, decline exponentially; with enough time, if $r\leq 0$, all lineages will go extinct with probability one.

Note that even if $r>0$, there is still a chance that all lineages will go extinct.

The parameter $\epsilon$ tells us how quickly new lineages turnover.




## Lineage-Through-Time Plots

One way to summarize the diversification is through a **lineage through time (LTT) plot**, which plots the number of lineages as a function of time.

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/ltt-example.png" width="500">
</div>

When the number of lineages is large, the LTT plot is expected to be linear on a log scale (as shown below). This pattern depends on the assumption that birth/death rates are constant over time, as well as the assumption that *all* descendant lineages have been sampled ("complete taxon sampling"). 

<div align="center">
  <img src="https://github.com/sungsik-kong/phylo-simulation/blob/main/Figures/ltt-example-loglinear-growth.png" width="500">
</div>

However, interpreting deviations from this pattern is fraught with difficulties and caution is warranted when attempting to make inferences from them. First, when only extant taxa are observed, birth-death trees (and hence the associated LTTs) do not contain enough information to uniquely identify both $\mu$ and $\lambda$ (see [4](#fn4); but also [5](#fn5)). Hence, an observed pattern may be consistent with multiple diversification histories. Second, LTT plots are affected by subtle and nontrivial sources of bias. For example, sampling only species trees with a large number of surviving species (e.g., to model clades which are highly diverse in the present day) means that one is _conditioning_ on a large number of surviving species; such trees are more likely to have early diversifications than typical [6](#fn6). To give another example, incomplete taxon sampling will produce the same sorts of patterns as a decline in birth rate (or increase in death rate) (see [3](#fn3)). 


## Limitations of this discussion

So far we have considered only the **simple birth-death process**, which assumes that the parameters $\mu$ and $\lambda$ (or equivalently, $r$ and $\epsilon$) are (1) constant throughout time, and (2) are the same for all lineages in the tree. The first assumption is not appropriate for persisting over long geological time scales (e.g., due to mass extinction events), and the second assumption is unrealistic for large, highly diverse clades.



# References

<a id="fn1"></a>
[1] Luke J. Harmon, Phylogenetic Comparative Methods (2019). Chapter 10, https://lukejharmon.github.io/pcm/chapter10_birthdeath/#section-10.2-the-birth-death-model

<a id="fn2"></a>
[2] David G. Kendall, On the Generalized 'Birth-and-Death' Process, Ann. Math. Statist. 19(1): 1-15 (March, 1948). [DOI: 10.1214/aoms/1177730285 ](https://doi.org/10.1214/aoms/1177730285)

<a id="fn3"></a>
[3] Sean Nee, Robert M. May, and Paul H. Harvey, The reconstructed evolutionary process, Phil. Trans. R. Soc. London. B (1994). [DOI: 10.1098/rstb.1994.0068](https://doi.org/10.1098/rstb.1994.0068)

<a id="fn4"></a>
[4] Stilianos Louca and Matthew W. Pennell, Extant timetrees are consistent with a myriad of diversification histories, Nature (2020). [DOI: 10.1038/s41586-020-2176-1](https://doi.org/10.1038/s41586-020-2176-1)

<a id="fn5"></a>
[5] Brandon Legried and Jonathan Terhorst, A class of identifiable phylogenetic birth–death models, Proc. Natl. Acad. Sci. U.S.A. (2022) [DOI: 10.1073/pnas.2119513119](https://doi.org/10.1073/pnas.2119513119)

<a id="fn6"></a>
[6] G. E. Budd and R. P. Mann, Two Notorious Nodes: A Critical Examination of Relaxed Molecular Clock Age Estimates of the Bilaterian Animals and Placental Mammals. Syst Biol. (2024) [DOI: 10.1093/sysbio/syad057](https://doi.org/10.1093/sysbio/syad057)