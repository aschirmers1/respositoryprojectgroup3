### Part 7: Root and Visualize the Concatenated ML and ASTRAL Species Trees

The concatenated maximum likelihood tree and ASTRAL species tree were rooted using *Ornithorhynchus anatinus* (platypus) as the outgroup. The platypus was selected because it belongs to Monotremata, which diverged from the lineage leading to marsupial and placental mammals.

GoTree was used to root both trees, and Biopython and Matplotlib were used to visualize their topologies and branch support values.

The commands were adapted from the Class 25 phylogenomic analysis tutorial.

#### 1. Create a directory for the species tree comparison

```bash
mkdir -p ~/group_3_project/tree_comparison
```

#### 2. Copy the concatenated ML and ASTRAL species trees into the comparison directory

```bash
cp ~/group_3_project/concatenated_partitioned.treefile ~/group_3_project/tree_comparison/

cp ~/group_3_project/astral_analysis/astral_tree.nwk ~/group_3_project/tree_comparison/
```

#### 3. Change to the tree comparison directory

```bash
cd ~/group_3_project/tree_comparison
```

#### 4. Root the concatenated maximum likelihood tree

```bash
gotree reroot outgroup -i concatenated_partitioned.treefile Ornithorhynchus_anatinus > concatenated_partitioned_og_root.tree
```

**Used ChatGPT to get accurate code for rooting the ML Tree since the class code didn’t include it**
- `gotree reroot outgroup`: Roots a phylogenetic tree using a specified outgroup.
- `-i`: Specifies the input tree file in Newick format.
- `Ornithorhynchus_anatinus`: Specifies the species used as the outgroup.
- `>`: Redirects the rooted tree into a new output file.

#### 5. Root the ASTRAL species tree using the same outgroup

```bash
gotree reroot outgroup -i astral_tree.nwk Ornithorhynchus_anatinus > astral_tree_og_root.nwk
```

#### 6. Visualize both phylogenetic trees with branch support values

```bash
python - << 'EOF'
from Bio import Phylo
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

trees = [
    ("concatenated_partitioned_og_root.tree", "ML concatenation tree (IQ-TREE)\nsupport: ultrafast bootstrap (%)"),
    ("astral_tree_og_root.nwk", "MSC tree (ASTRAL)\nsupport: local posterior probability")
]

fig, axes = plt.subplots(1, 2, figsize=(14, 8))

for ax, (file, title) in zip(axes, trees):
    tree = Phylo.read(file, "newick")
    tree.ladderize(reverse=True)

    if "astral" in file:
        for clade in tree.find_clades():
            clade.branch_length = 1

    for tip in tree.get_terminals():
        tip.name = tip.name.replace("_", " ")

    Phylo.draw(tree, axes=ax, do_show=False,
               label_func=lambda c: c.name if c.is_terminal() else None,
               branch_labels=lambda c: c.confidence if not c.is_terminal() else None)

    ax.set_title(title, fontsize=11)
    ax.set_ylabel("")
    ax.set_yticks([])

    for side in ("top", "right", "left"):
        ax.spines[side].set_visible(False)

axes[0].set_xlabel("substitutions per site")
axes[1].set_xlabel("")
axes[1].set_xticks([])
axes[1].spines["bottom"].set_visible(False)

plt.tight_layout()
plt.savefig("tree_comparison.pdf")
plt.savefig("tree_comparison.png", dpi=300)
EOF
```
#### 9. Exit Erdos

```bash
exit
```
#### 10. Transfer the figures from Erdos to the local computer

```bash
scp username@erdos.dsm.fordham.edu:~/group_3_project/tree_comparison/tree_comparison.pdf ~/Downloads/

scp username@erdos.dsm.fordham.edu:~/group_3_project/tree_comparison/tree_comparison.png ~/Downloads/
```
#### 11. Open the phylogenetic tree comparison

```bash
open ~/Downloads/tree_comparison.png
```
#### 12. Alternate PDF version

```bash
open ~/Downloads/tree_comparison.pdf
```

#### Results

Both phylogenetic trees were successfully rooted using *Ornithorhynchus anatinus* as the outgroup and visualized with their respective branch support values.

![Comparison of concatenated ML and ASTRAL species trees](tree_comparison.png)

**Figure 1.** Comparison of the concatenated maximum likelihood tree inferred using IQ-TREE (left) and the multispecies coalescent species tree inferred using ASTRAL (right). Branch support values represent ultrafast bootstrap percentages for the ML tree and local posterior probabilities for the ASTRAL tree. Branch lengths in the ASTRAL tree were standardized for visualization.

Both methods recovered the same tree topology but differed in branch support values.

| Clade | ML ultrafast bootstrap (%) | ASTRAL local posterior probability |
|---|---:|---:|
| Dog + Dolphin | 82 | 0.49 |
| Laurasiatheria | 100 | 1.00 |
| Mouse + Treeshrew | 63 | 0.95 |
| Euarchontoglires | 100 | 1.00 |
| Boreoeutheria | 100 | 0.98 |
| Boreoeutheria + Armadillo | 61 | 0.46 |
| Placental mammals | 100 | 1.00 |

Both trees strongly supported several major mammalian clades, including Laurasiatheria, Euarchontoglires, and placental mammals. However, differences in branch support were observed for the dog–dolphin and mouse–treeshrew relationships, as well as the placement of the armadillo relative to Boreoeutheria.

The similarity between the two tree topologies was subsequently quantified using the Robinson–Foulds distance in Part 8.

#### Alternative Tools

Alternative tools for rooting and visualizing phylogenetic trees include FigTree, Interactive Tree of Life (iTOL), and the R package ggtree.

#### Limitations

Ultrafast bootstrap percentages and local posterior probabilities represent different measures of branch support and are not directly equivalent. Additionally, the ASTRAL tree was displayed with uniform branch lengths, meaning that the visualization cannot be used to compare branch lengths between the two trees.

#### Sources and References

- [Fordham Bioinformatics Course Repository – Class 25](https://github.com/josebarbamontoya/fordham_bioinformatics)
- [GoTree Documentation](https://github.com/evolbioinfo/gotree)
- [Biopython Phylogenetics Tutorial](https://biopython.org/docs/latest/Tutorial/chapter_phylo.html)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [UFBoot2 – Hoang et al. (2018)](https://doi.org/10.1093/molbev/msx281)
- [ASTRAL Local Posterior Probabilities – Sayyari and Mirarab (2016)](https://doi.org/10.1093/molbev/msw079)
