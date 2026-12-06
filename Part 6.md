### Part 5: Infer a Concatenated Maximum Likelihood Tree

A concatenated maximum likelihood (ML) tree was inferred using IQ-TREE version 2.4.0. The ten aligned loci were combined into a partitioned dataset, allowing each locus to have its own nucleotide substitution model while estimating a shared phylogenetic tree.

#### 1. Create a partition file specifying the ten aligned loci

```bash
echo "#NEXUS" > partitions.nex
echo "BEGIN SETS;" >> partitions.nex

for i in {21..30}; do
    echo "    charset locus_${i} = raw_data/locus_${i}.fasta.mafft.fasta: *;" >> partitions.nex
done

echo "END;" >> partitions.nex
```

The NEXUS partition file specifies the location of each aligned locus, allowing IQ-TREE to combine the ten alignments without creating an additional directory.

#### 2. Perform partitioned maximum likelihood analysis

```bash
iqtree2 -p partitions.nex -m MFP -B 1000 -bnni -T 5 --prefix concatenated_partitioned
```

The `-p` option specifies a partitioned analysis, allowing each locus to have its own substitution model while estimating a shared tree topology with proportional branch lengths. ModelFinder and ultrafast bootstrapping were performed using the same settings as in Part 4. The `--prefix` option specifies the output filename prefix.

#### 3. Examine the concatenated maximum likelihood tree

```bash
cat concatenated_partitioned.treefile
```

#### 4. Report the best-fit substitution model for each locus in the concatenated analysis

```bash
cat concatenated_partitioned.best_scheme.nex
```

#### 5. Report the log-likelihood of the concatenated maximum likelihood tree

```bash
grep "BEST SCORE FOUND :" concatenated_partitioned.log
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

- [Fordham Bioinformatics Course Repository](https://github.com/josebarbamontoya/fordham_bioinformatics)
- [IQ-TREE Advanced Tutorial – Partitioned Analysis](https://www.iqtree.org/doc/Advanced-Tutorial)
- [IQ-TREE Command Reference](https://www.iqtree.org/doc/Command-Reference)
- [IQ-TREE Substitution Models](https://www.iqtree.org/doc/Substitution-Models)
- [IQ-TREE 2 – Minh et al. (2020)](https://doi.org/10.1093/molbev/msaa015)
- [ModelFinder – Kalyaanamoorthy et al. (2017)](https://doi.org/10.1038/nmeth.4285)
