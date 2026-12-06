### Part 6: Infer a species tree under the multispecies coalescent.

A species tree was inferred under the multispecies coalescent model using ASTRAL. The ten individual maximum likelihood (ML) gene trees previously generated using IQ-TREE were combined into a single Newick file and used as input for ASTRAL, allowing for the estimation of a species tree while accounting for potential gene tree discordance due to incomplete lineage sorting (ILS). Branch support was assessed using local posterior probabilities.

The commands were adapted from the Class 25 phylogenomic analysis tutorial.

### 1. Install ASTRAL, GoTree, Biopython, and Matplotlib

```bash
conda install -c bioconda -c conda-forge astral-tree gotree biopython matplotlib
```

### 2. Create a directory for the ASTRAL analysis

```bash
mkdir -p ~/group_3_project/astral_analysis
```

#### 3. Combine the ten individual ML gene trees into a single Newick file

```bash
cat raw_data/*mafft.fasta.treefile > ~/group_3_project/astral_analysis/10_ml_trees.nwk
```

#### 4. Change to the ASTRAL analysis directory

```bash
cd ~/group_3_project/astral_analysis
```

#### 5. Infer a species tree using ASTRAL

```bash
astral -i 10_ml_trees.nwk -o astral_tree.nwk 2> out.log
```

#### 6. Examine the ASTRAL analysis results

```bash
cat out.log
```

#### 7. Examine the inferred species tree in Newick format

```bash
cat astral_tree.nwk
```

#### Results

A concatenated maximum likelihood tree was successfully inferred from the ten aligned loci, comprising a total of 54,403 nucleotide sites from ten mammalian species.

The best-fit substitution models selected during the individual gene tree analyses and the partitioned concatenated analysis are compared below.

| Locus | Gene | Individual gene tree model | Concatenated best-fit model |
|---|---|---|---|
| 21 | *Il12b* | TPM3+G4 | TPM3+G4 |
| 22 | *Rubcnl* | TPM3+G4 | TPM3+G4 |
| 23 | *Rnf111* | TPM2+G4 | HKY+F+G4 |
| 24 | *Sos1* | K3Pu+F+G4 | K3Pu+F+G4 |
| 25 | *Col4a3* | GTR+F+G4 | TIM2+F+I+R2 |
| 26 | *Otof* | TIM3+F+R3 | TIM3+F+R3 |
| 27 | *Akap6* | TIM+F+G4 | GTR+F+G4 |
| 28 | *Igsf10* | GTR+F+I+G4 | GTR+F+I+G4 |
| 29 | *Pcnt* | GTR+F+I+G4 | GTR+F+I+G4 |
| 30 | *Dmxl1* | TPM3u+F+G4 | TPM3u+F+G4 |

Seven of the ten loci retained the same best-fit substitution model in both analyses. Different substitution models were selected for loci 23, 25, and 27.

#### Comparison of Log-Likelihoods

| Analysis | Log-likelihood |
|---|---:|
| Sum of individual ML gene tree log-likelihoods | -260,770.198 |
| Concatenated partitioned ML tree | -261,401.709 |
| Difference (individual − concatenated) | 631.511 |

The sum of the individual gene tree log-likelihoods was higher than the log-likelihood of the concatenated maximum likelihood tree by 631.511. This difference is expected because individual gene tree analyses allow each locus to have its own tree topology and branch lengths, whereas the concatenated analysis estimates a shared topology with proportional branch lengths across loci.

However, a higher log-likelihood does not necessarily indicate a more accurate representation of the species' evolutionary relationships.

The resulting concatenated maximum likelihood tree was saved in Newick format as `concatenated_partitioned.treefile` and will be compared with the multispecies coalescent tree inferred in Part 6.

#### Alternative Tools

Alternative programs for partitioned maximum likelihood phylogenetic inference include RAxML-NG and GARLI.

#### Limitations

Concatenation assumes that the loci share a common evolutionary tree topology. However, individual gene trees may have different evolutionary histories due to processes such as incomplete lineage sorting. Although partitioning accounts for differences in substitution patterns and evolutionary rates among loci, it does not explicitly account for gene tree discordance.

#### Sources and References

- [Fordham Bioinformatics Course Repository – Class 25](https://github.com/josebarbamontoya/fordham_bioinformatics)
- [IQ-TREE Advanced Tutorial – Partitioned Analysis](https://www.iqtree.org/doc/Advanced-Tutorial)
- [IQ-TREE Command Reference](https://www.iqtree.org/doc/Command-Reference)
- [IQ-TREE Substitution Models](https://www.iqtree.org/doc/Substitution-Models)
- [IQ-TREE 2 – Minh et al. (2020)](https://doi.org/10.1093/molbev/msaa015)
- [ModelFinder – Kalyaanamoorthy et al. (2017)](https://doi.org/10.1038/nmeth.4285)
