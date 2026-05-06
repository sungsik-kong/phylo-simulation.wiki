# Coalescent Thinking
##From Species Trees to Gene Trees

# 1. The Big Idea

A species tree represents the history of species.

But genes inside those species also have their own histories.

These histories are called **gene trees**.

Importantly:

> Gene trees do not always match the species tree.

The coalescent process helps explain why.

---

# 2. Looking Backward in Time

In phylogenetics, we often think backward in time.

Instead of asking:

> "How did species split?"

we ask:

> "Where did these gene copies come from?"

As we trace lineages backward, they eventually merge into common ancestors.

This merging process is called **coalescence**.

---

# 3. Species Tree vs Gene Tree

Example species tree:

```text
((Human,Chimpanzee),Gorilla);
```

Expected gene tree:

```text
((Human,Chimpanzee),Gorilla);
```

But another gene may produce:

```text
((Human,Gorilla),Chimpanzee);
```

or

```text
((Chimpanzee,Gorilla),Human);
```

This happens because ancestral populations may contain multiple genetic lineages simultaneously.

---

# 4. Incomplete Lineage Sorting (ILS)

When gene trees differ from the species tree due to random ancestry patterns, this is called:

## Incomplete Lineage Sorting (ILS)

ILS is very common when speciation events happen rapidly.

---

# 5. Why This Matters

Different genes may support different evolutionary histories.

Therefore:

- one gene tree is often insufficient
- genome-scale data is important
- statistical models are needed

Modern phylogenetics often models:

- species trees
- gene trees
- coalescent processes

together.

---

# Activity: Simulating Coalescence with Students

## Goal

Understand how lineages merge backward in time.

# ACTIVITY GOES HERE

# Discussion Questions

- Would repeating the activity produce the same tree?
- Why or why not?
- How could this differ from the species tree?
- What happens if speciation events occur very rapidly?

---

# Key Takeaway

The coalescent process explains why:

- genes have different histories
- gene trees vary across the genome
- phylogenetics is fundamentally probabilistic