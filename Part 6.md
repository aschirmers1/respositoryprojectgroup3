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

A species tree was successfully inferred under the multispecies coalescent model using ASTRAL version 5.7.8. All ten individual maximum likelihood gene trees were included in the analysis, each containing the same ten mammalian species, with no missing taxa.

The inferred species tree agreed with 85.52% of the quartet relationships represented across the ten individual gene trees, indicating substantial phylogenetic concordance alongside some gene tree discordance.

Branch support was assessed using local posterior probabilities. The resulting species tree was saved in Newick format as astral_tree.nwk and will be rooted and visualized alongside the concatenated maximum likelihood tree in Part 7.

#### Alternative Tools

Alternative programs for species tree inference from individual gene trees include MP-EST and ASTRID.

#### Limitations

ASTRAL species tree inference depends on the accuracy of the individual input gene trees. Gene tree estimation errors resulting from limited phylogenetic signal, alignment inaccuracies, or unsuitable substitution models may influence the inferred species tree.

Additionally, the analysis was restricted to ten loci. ASTRAL specifically warned that local posterior probabilities should be interpreted cautiously because the effective number of genes contributing information to each internal branch was only ten.

Although ASTRAL accounts for potential gene tree discordance due to incomplete lineage sorting (ILS), the observed discordance cannot be attributed exclusively to this biological process.

#### Sources and References

- [Fordham Bioinformatics Course Repository – Class 25](https://github.com/josebarbamontoya/fordham_bioinformatics)
- [ASTRAL Official Repository](https://github.com/smirarab/ASTRAL)
- [ASTRAL Official Tutorial](https://github.com/smirarab/ASTRAL/blob/master/astral-tutorial.md)
- [ASTRAL – Mirarab et al. (2014)](https://doi.org/10.1093/bioinformatics/btu462)
- [ASTRAL-III – Zhang et al. (2018)](https://doi.org/10.1186/s12859-018-2129-y)
- [Local Posterior Probabilities – Sayyari and Mirarab (2016)](https://doi.org/10.1093/molbev/msw079)
