# Comparative Phylogenomic Analysis of Ten Mammalian Species

**Group 3:** Averi Schirmers, Michelle Kordov, and Sofia Hernandez-Suarez  
**Course:** CISC 4020 – Bioinformatics  
**Instructor:** Dr. Jose Barba-Montoya  
**Institution:** Fordham University  
**Semester:** Fall 2026

## Research Question

How does the choice of phylogenomic inference method influence the reconstruction of mammalian evolutionary relationships?

## Research Goal

The goal of this project is to reconstruct evolutionary relationships among ten mammalian species using ten orthologous nucleotide loci obtained from the OrthoMaM database. 

## Approach and Rationale

Two phylogenomic inference methods were implemented and compared:

- **Partitioned concatenated maximum likelihood (ML) using IQ-TREE:** Combines sequence alignments from multiple loci to infer a single species tree while accounting for differences in nucleotide substitution patterns among loci (Minh et al., 2020).
- **Multispecies coalescent (MSC) using ASTRAL:** Reconstructs a species tree from individual gene trees while accounting for potential gene tree discordance arising from incomplete lineage sorting (Zhang et al., 2018).

These approaches were selected because individual genes may have evolutionary histories that differ from the overall species history. Concatenation may produce misleading species tree estimates under certain conditions of gene tree discordance (Kubatko & Degnan, 2007). Comparing these methods allows us to evaluate whether their different assumptions influence the recovered evolutionary relationships.

The Robinson–Foulds (RF) distance was used to quantify differences between species tree topologies (Robinson & Foulds, 1981).

## Alternative Approaches

Alternative approaches include neighbor-joining, maximum parsimony, Bayesian phylogenetic inference, and unpartitioned maximum likelihood analysis.

## Key Findings

Both IQ-TREE and ASTRAL recovered identical unrooted species tree topologies, as demonstrated by a Robinson–Foulds distance of 0 and a normalized RF distance of 0.000. However, differences in branch support were observed between the two methods.

| Evolutionary Relationship | IQ-TREE (Ultrafast Bootstrap) | ASTRAL (Local Posterior Probability) |
|---|---:|---:|
| Dog–dolphin | 82% | 0.49 |
| Mouse–treeshrew | 63% | 0.95 |
| Armadillo + Boreoeutheria | 61% | 0.46 |
| Laurasiatheria | 100% | 1.00 |
| Euarchontoglires | 100% | 1.00 |
| Boreoeutheria | 100% | 0.98 |

Although both methods recovered consistent evolutionary relationships, differences in branch support demonstrate that topological agreement does not necessarily imply equivalent statistical support. Ultrafast bootstrap values and local posterior probabilities represent different statistical measures and should not be interpreted as directly equivalent.

## Repository Organization

| Section | Description |
|---|---|
| Part 1 | Download and inspect the dataset |
| Part 2 | Identify loci using BLAST |
| Part 3 | Perform multiple sequence alignment |
| Part 4 | Infer individual maximum likelihood gene trees |
| Part 5 | Perform partitioned concatenated maximum likelihood analysis |
| Part 6 | Infer the ASTRAL species tree |
| Part 7 | Root and visualize the species trees |
| Part 8 | Compare species tree topologies |
| Challanges | |
| Conclusion |  |
| References |  |

All analyses were conducted on Fordham University's Erdos remote server. Detailed commands, results, interpretations, and limitations are provided in the corresponding sections.
