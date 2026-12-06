### Part 8: Compare the Concatenated ML and ASTRAL Species Tree Topologies

The Robinson–Foulds (RF) distance was calculated using GoTree to quantify topological differences between the concatenated maximum likelihood tree and the ASTRAL species tree. The RF distance measures the number of bipartitions present in one tree but absent in the other.

The commands were adapted from the Class 25 phylogenomic analysis tutorial.

#### 1. Connect to the remote Erdos server using SSH

Replace `username` with your own Erdos username.

```bash
ssh username@erdos.dsm.fordham.edu
```

#### 2. Generate unrooted copies of both species trees

```bash
gotree unroot -i concatenated_partitioned_og_root.tree -o concatenated_unrooted.tree

gotree unroot -i astral_tree_og_root.nwk -o astral_unrooted.nwk
```

Unrooted copies were generated to compare tree topologies independently of root placement while preserving the rooted trees created in Part 7.

#### 3. Calculate the Robinson–Foulds distance between the two trees

```bash
rf=$(gotree compare trees --rf -i concatenated_unrooted.tree -c astral_unrooted.nwk)
```

#### 4. Count the number of taxa

```bash
n=$(gotree labels -i concatenated_unrooted.tree | wc -l)
```

#### 5. Calculate the maximum and normalized RF distances

```bash
awk -v rf=$rf -v n=$n 'BEGIN {printf "RF distance: %d\nMaximum RF: %d\nNormalized RF: %.3f\n", rf, 2*(n-3), rf/(2*(n-3))}' | tee rf_distance.txt
```

The maximum possible RF distance between two fully resolved, unrooted trees containing the same taxa is calculated as `2(n-3)`, where `n` represents the number of taxa. The normalized RF distance is calculated by dividing the observed RF distance by the maximum possible RF distance.

#### Results

The following results were obtained:

| Metric | Result |
|---|---:|
| Number of taxa | 10 |
| Robinson–Foulds distance | 0 |
| Maximum possible RF distance | 14 |
| Normalized RF distance | 0.000 |

An RF distance of zero indicates that the concatenated maximum likelihood tree and the ASTRAL species tree recovered identical tree topologies. All seven internal bipartitions were shared between the two trees.

#### Discussion

The identical tree topologies suggest that the concatenated maximum likelihood and multispecies coalescent approaches recovered consistent evolutionary relationships among the ten mammalian species using the selected loci.

Despite this topological agreement, differences in branch support were observed between the two methods, particularly for the dog–dolphin and mouse–treeshrew relationships and the placement of the armadillo relative to Boreoeutheria.

Although both approaches recovered the same species tree topology, this does not rule out incomplete lineage sorting or discordance among individual gene trees. Rather, the results suggest that the overall phylogenetic signal across the ten loci was sufficient for both methods to recover the same relationships.

#### Alternative Tools

Alternative tools for calculating phylogenetic tree distances include DendroPy and the R package phangorn.

#### Limitations

The Robinson–Foulds distance measures differences in tree topology but does not account for branch lengths or branch support values. Therefore, an RF distance of zero does not indicate that the two trees are identical in every respect.

Additionally, the analysis was limited to ten loci and ten mammalian species. Including additional loci and taxa could provide a more comprehensive assessment of agreement between the two phylogenetic inference methods.

#### Sources and References

- [Fordham Bioinformatics Course Repository – Class 25](https://github.com/josebarbamontoya/fordham_bioinformatics)
- [GoTree Documentation](https://github.com/evolbioinfo/gotree)
- Robinson, D. F., & Foulds, L. R. (1981). Comparison of phylogenetic trees. *Mathematical Biosciences, 53*(1–2), 131–147. https://doi.org/10.1016/0025-5564(81)90043-2
