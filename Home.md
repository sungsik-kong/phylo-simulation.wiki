Welcome to the phylo-simulation wiki!

https://www.iscb.org/ismb2026/whats-happening/tutorials#ip4

Tutorial IP4: Generating realistic synthetic biological data using phylogenetics

Room: Jefferson West
Date: July 12, 2026
Start Time: 14:00
End Time: 18:00
Max Participants: 20

Sungsik Kong, Research Scientist, RIKEN Center for Interdisciplinary Theoretical and Mathematical Sciences, Saitama, Japan
Max Hill, Temporary Assistant Professor, Department of Mathematics, University of Hawai’i at Manoa, HI, USA

Synthetic data are essential for developing bioinformatics tool and for constructing training datasets for artificial intelligence model development. More specifically, synthetic biological data with known true parameter values are crucial for evaluating the performance of the developed methods. However, selecting appropriate parameters for producing biologically realistic data requires substantial biological knowledge. In this tutorial, we provide foundational theoretical and biological background for generating synthetic biological data, including species trees, gene trees within those species trees, and sequence data derived from those gene trees, along with hands-on experience in computationally generating them. We discuss the Yule model and the birth-death model for species tree generation, the multispecies coalescent for gene tree generation, and models of sequence evolution ranging from the simplest Jukes-Cantor to more complex General Time Reversible models for DNA sequence generation. We utilize R package phytools for species tree generation, ms for gene tree generation, and seq-gen for DNA sequence generation. Finally, we examine critical assumptions underlying these simulations and how altering parameter settings such as speciation and extinction rates, population sizes and speciation times, and base frequencies and transition rates produces datasets that convey specific biological scenarios.

Learning Objectives

Generate synthetic biological data, including species trees, gene trees, and DNA sequence data, using popular computational tools.
Gain an overview of input structure of the software for generating synthetic biological data, including its capabilities and limitations.
Understand the basic statistical models used in phylogenetics and population genetics, along with the underlying biological assumptions.
Develop foundational knowledge of how variations in parameter values in synthetic data generation relate to biological scenarios, such as:
Branch lengths (coalescent units, expected number of mutations, generations)
Speciation and extinction rates
Population size
Mutation and/or nucleotide substitution rates, transition and transversion rates
Sequence length and number of loci
Recognize potential applications and uses of the generated synthetic data (e.g., machine learning training)

Intended Audience and Level

We welcome those who are interested in using synthetic biological data for various purposes, including phylogenetic or bioinformatic methods and machine learning model development, but with little or no prior knowledge of biology.  The course will provide a brief introduction to relevant theoretical backgrounds useful to understand the procedure.  Some experiences with command line interface (or R, Python, or Julia programming language) would be highly preferred. Laptop computers with an Internet connection will be required.

Schedule


14:00-14:45 | Introduction and preliminaries: Basic background on phylogeneticsExplain how to read and write phylogenies and interpret their biological meaning.Find linkage between species phylogenies with rates of speciation and extinction.Introduce the elements of “basic coalescent thinking” for understanding how the coalescent model relates gene trees and species trees.Provide a brief introduction to models of sequence evolution.
-- | --
14:45-15:45 | Hands-on activity: Generating species trees and gene treesWe use the R package phytools to generate species trees.We use software ms for gene tree generation for a fixed species tree.
15:45-16:00 | Coffee break
16:00-18:00 | Hands-on activity: Generating DNA sequencesWe employ seq-gen to generate multiple sequence alignments for a given gene tree.If time permits, we will touch on the basic use of the R package SiPhyNetworks and the Julia package PhyloCoalSimulations to generate species networks and gene trees under those networks, respectively.

