### Part 4: Infer Maximum Likelihood Gene Trees

Maximum likelihood (ML) gene trees were inferred for each of the ten aligned loci using IQ-TREE version 2.4.0. Maximum likelihood estimates the phylogenetic tree that maximizes the probability of observing the sequence data under a specified evolutionary model.

ModelFinder was used to select the best-fit nucleotide substitution model for each locus according to the Bayesian Information Criterion (BIC). Branch support was estimated using 1,000 ultrafast bootstrap replicates.

The commands were adapted from the Class 25 phylogenomic analysis tutorial.

#### 1. Activate the bioinformatics environment

```bash
conda activate bioinformatics
```

#### 2. Install IQ-TREE

```bash
conda install -c conda-forge -c bioconda iqtree=2.4.0
```

#### 3. Perform maximum likelihood analysis for each locus

```bash
for file in raw_data/*mafft.fasta; do
    iqtree2 -s "$file" -m MFP -B 1000 -bnni -T 5
done
```

#### 4. Report the best-fit substitution model for each locus

```bash
grep "Best-fit model according to BIC:" raw_data/*mafft.fasta.iqtree
```

#### 5. Report the log-likelihood of each gene tree

```bash
grep "BEST SCORE FOUND :" raw_data/*mafft.fasta.log
```

#### 6. Sum the log-likelihoods of the ten gene trees

```bash
grep "BEST SCORE FOUND :" raw_data/*mafft.fasta.log | awk '{sum += $NF} END {printf "Sum of gene tree log-likelihoods: %.3f\n", sum}'
```

#### Results

Maximum likelihood gene trees were successfully inferred for all ten loci. ModelFinder selected eight distinct nucleotide substitution model specifications across the ten loci, suggesting differences in nucleotide substitution patterns, nucleotide frequencies, and rate variation among sites.

The locus table from Part 3 was expanded to include the best-fit nucleotide substitution model and maximum likelihood log-likelihood for each gene tree.

| Locus | Gene | Top-hit accession | Gene name | Biological function | Alignment length (sites) | Best-fit model | Log-likelihood |
|---|---|---|---|---|---:|---|---:|
| 21 | *Il12b* | NM_001303244.1 | Interleukin 12B | Regulation of immune responses | 996 | TPM3+G4 | -5,433.009 |
| 22 | *Rubcnl* | XM_011245078.4 | Rubicon-like autophagy enhancer | Regulation of autophagy | 1,989 | TPM3+G4 | -11,152.259 |
| 23 | *Rnf111* | XM_006511578.5 | Ring finger protein 111 | Protein ubiquitination and regulation | 2,988 | TPM2+G4 | -10,264.430 |
| 24 | *Sos1* | NM_009231.2 | SOS Ras/Rac guanine nucleotide exchange factor 1 | Ras-mediated intracellular signaling | 4,006 | K3Pu+F+G4 | -13,168.805 |
| 25 | *Col4a3* | NM_007734.3 | Collagen type IV alpha 3 chain | Structural component of basement membranes | 5,004 | GTR+F+G4 | -26,015.148 |
| 26 | *Otof* | XM_017321185.2 | Otoferlin | Neurotransmitter release in auditory hair cells | 6,003 | TIM3+F+R3 | -23,919.902 |
| 27 | *Akap6* | XM_030246699.2 | A-kinase anchoring protein 6 | Organization of intracellular signaling | 6,978 | TIM+F+G4 | -31,022.829 |
| 28 | *Igsf10* | XM_036163102.1 | Immunoglobulin superfamily member 10 | Neuronal migration during development | 7,902 | GTR+F+I+G4 | -45,142.338 |
| 29 | *Pcnt* | XM_011243383.4 | Pericentrin | Centrosome organization and mitotic spindle formation | 9,369 | GTR+F+I+G4 | -57,149.540 |
| 30 | *Dmxl1* | NM_001081371.2 | Dmx-like 1 | V-ATPase assembly and organelle acidification | 9,168 | TPM3u+F+G4 | -37,501.938 |
| **Total** | — | — | — | — | **54,403** | — | **-260,770.198** |



Model notation:

- `TPM`: Three-parameter substitution model.
- `K3P`: Kimura three-parameter substitution model.
- `TIM`: Transitional substitution model.
- `GTR`: General Time Reversible substitution model.
- `u`: Indicates a model variant allowing unequal nucleotide frequencies for the TPM and K3P    models used here.
- `+F`: Empirical nucleotide frequencies.
- `+G4`: Gamma-distributed rate variation across four categories.
- `+I`: A proportion of invariant sites.
- `+R3`: FreeRate model with three rate categories.

The sum of the log-likelihoods of the ten individual gene trees was -260,770.198. This value will be compared with the log-likelihood of the concatenated maximum likelihood tree in Part 5.


#### Alternative Tools

Alternative programs for maximum likelihood phylogenetic inference include RAxML-NG and PhyML.

#### Limitations

Maximum likelihood gene tree inference depends on the accuracy of the sequence alignments and the suitability of the selected substitution models. Individual gene trees may differ from the species tree because of biological processes such as incomplete lineage sorting or methodological factors like gene tree estimation error.

#### Sources and References

- [Fordham Bioinformatics Course Repository – Class 25](https://github.com/josebarbamontoya/fordham_bioinformatics)
- [IQ-TREE Official Documentation](https://www.iqtree.org/doc/)
- [IQ-TREE Command Reference](https://www.iqtree.org/doc/Command-Reference)
- [IQ-TREE Substitution Models](https://www.iqtree.org/doc/Substitution-Models)
- [IQ-TREE Tutorial](https://www.iqtree.org/doc/Tutorial)
- [ModelFinder – Kalyaanamoorthy et al. (2017)](https://doi.org/10.1038/nmeth.4285)
- [IQ-TREE 2 – Minh et al. (2020)](https://doi.org/10.1093/molbev/msaa015)
- [UFBoot2 – Hoang et al. (2018)](https://doi.org/10.1093/molbev/msx281)
