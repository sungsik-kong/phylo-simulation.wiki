# Welcome to the *phylo-simulation* Wiki 🌳🧬

> **ISMB 2026 Tutorial IP4**  
> *Generating Realistic Synthetic Biological Data Using Phylogenetics*

---

## 📍 Tutorial Information

| | |
|--|--|
| **Room** | Jefferson West |
| **Date** | July 12, 2026 |
| **Time** | 14:00 – 18:00 |
| **Max Participants** | 20 |
| **Tutorial Link** | https://www.iscb.org/ismb2026/whats-happening/tutorials#ip4 |

---

## 👨‍🏫 Instructors

### Sungsik Kong
Research Scientist  
RIKEN Center for Interdisciplinary Theoretical and Mathematical Sciences (iTHEMS)  
Saitama, Japan

### Max Hill
Temporary Assistant Professor  
Department of Mathematics  
University of Hawai‘i at Mānoa  
Hawai‘i, USA

---

# 🧪 About This Tutorial

Synthetic biological data are essential for:

- Developing and benchmarking bioinformatics tools
- Evaluating phylogenetic methods
- Training artificial intelligence and machine learning models
- Understanding evolutionary processes under controlled scenarios

In this tutorial, we introduce the theoretical and computational foundations for generating:

- **Species trees**
- **Gene trees**
- **DNA sequence data**

Participants will gain hands-on experience using widely used phylogenetic simulation software, while also learning the biological assumptions behind the models.

---

# 🧠 Topics Covered

We will discuss:

- The **Yule model** and **birth-death model** for species tree simulation
- The **multispecies coalescent** for gene tree generation
- Models of sequence evolution, from:
  - Jukes-Cantor (JC69)
  - to General Time Reversible (GTR)

We will use:

| Purpose | Software |
|--|--|
| Species tree simulation | `phytools` (R) |
| Gene tree simulation | `ms` |
| DNA sequence simulation | `seq-gen` |

If time permits, we will also briefly introduce:

- `SiPhyNetworks` (R)
- `PhyloCoalSimulations` (Julia)

for simulations involving **species networks** and **reticulate evolution**.

---

# 🎯 Learning Objectives

By the end of this tutorial, participants will be able to:

✅ Generate realistic synthetic biological datasets  
✅ Simulate species trees, gene trees, and DNA sequences  
✅ Understand the biological meaning of key phylogenetic parameters  
✅ Interpret assumptions behind evolutionary simulation models  
✅ Connect parameter settings to biological scenarios

including:

- Branch lengths
- Population sizes
- Speciation/extinction rates
- Mutation and substitution rates
- Sequence length and number of loci

Participants will also explore how synthetic datasets can support:

- Benchmarking
- Statistical validation
- AI / machine learning applications

---

# 👥 Intended Audience

This tutorial is designed for:

- Bioinformaticians
- Computational scientists
- Machine learning researchers
- Students interested in biological data simulation

No strong biology background is required.

Some familiarity with:

- command line interfaces
- R, Python, or Julia

is highly recommended.

💻 Participants should bring a laptop with Internet access.

---

# 🕒 Schedule

| Time | Activity |
|--|--|
| **14:00 – 14:45** | **Introduction and Preliminaries**  <br>- Reading and writing phylogenies  <br>- Speciation and extinction processes  <br>- Basic coalescent thinking  <br>- Sequence evolution models |
| **14:45 – 15:45** | **Hands-on Activity: Species Trees and Gene Trees**  <br>- Simulating species trees with `phytools`  <br>- Generating gene trees using `ms` |
| **15:45 – 16:00** | ☕ Coffee Break |
| **16:00 – 18:00** | **Hands-on Activity: DNA Sequence Simulation**  <br>- Generating alignments using `seq-gen`  <br>- Optional introduction to network simulations |

---

# 🚀 Getting Started

Use the sidebar of this wiki to navigate through:

- Installation instructions
- Background concepts
- Hands-on activities
- Example datasets
- Software tutorials

Happy simulating! 🌿