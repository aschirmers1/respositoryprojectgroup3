### Part 3: Align the Sequences

Multiple sequence alignment (MSA) was performed using MAFFT version 7.526 to align the orthologous nucleotide sequences within each locus. Multiple sequence alignment infers homologous nucleotide positions across species by introducing gaps to account for potential insertion and deletion events, allowing for subsequent phylogenetic analysis.

The commands were adapted from the Class 17 MAFFT tutorial.

#### 1. Perform multiple sequence alignment for each locus. Remember to use your personal username. 

```bash
for file in raw_data/locus_{21..30}.fasta; do
    /u/erdos/students/yourusername/mafft-linux64/mafft.bat --auto "$file" > "$file".mafft.fasta
done
```
- `--auto`: Allows MAFFT to automatically select an alignment strategy based on the input data.
- `"$file"`: Specifies the input FASTA file.
- `> "$file".mafft.fasta`: Redirects the aligned sequences into a new FASTA file.

#### 2. Count the number of sequences in each alignment

```bash
grep -c '^>' raw_data/*mafft.fasta
```

#### 3. Preview the contents of the aligned FASTA files

```bash
for file in raw_data/*mafft.fasta; do
    echo "$file"
    head -n 20 "$file"
done
```
- `echo "$file"`: Displays the name of each alignment file.
- `head -n 20 "$file"`: Displays the first 20 lines of each aligned FASTA file to inspect its format and the gaps introduced during alignment.

#### 4. Calculate the alignment length (number of sites) for each locus

```bash
for file in raw_data/*mafft.fasta; do
    echo "$file"
    awk '/^>/{if(n++) exit; next} {len+=length($0)} END{print len}' "$file"
done
```

#### Results

All ten loci were successfully aligned using MAFFT, with each alignment retaining ten nucleotide sequences. MAFFT automatically selected the L-INS-i alignment strategy for loci 21–23 and the FFT-NS-i alignment strategy for loci 24–30.

Alignment lengths ranged from 996 to 9,369 nucleotide sites, with a combined alignment length of 54,403 sites.

The locus table from Part 2 was expanded to include the alignment length of each locus.

| Locus | Gene | Biological function | Alignment length (sites) |
|---|---|---|---:|
| 21 | *Il12b* | Regulation of immune responses | 996 |
| 22 | *Rubcnl* | Regulation of autophagy | 1,989 |
| 23 | *Rnf111* | Protein ubiquitination and regulation | 2,988 |
| 24 | *Sos1* | Ras-mediated intracellular signaling | 4,006 |
| 25 | *Col4a3* | Structural component of basement membranes | 5,004 |
| 26 | *Otof* | Neurotransmitter release in auditory hair cells | 6,003 |
| 27 | *Akap6* | Organization of intracellular signaling | 6,978 |
| 28 | *Igsf10* | Neuronal migration during development | 7,902 |
| 29 | *Pcnt* | Centrosome organization and mitotic spindle formation | 9,369 |
| 30 | *Dmxl1* | V-ATPase assembly and organelle acidification | 9,168 |
| **Total** | — | — | **54,403** |

#### Alternative Tools

Alternative tools for performing multiple sequence alignment include MUSCLE and Clustal Omega.

#### Limitations

Multiple sequence alignment can introduce uncertainty in regions containing insertions, deletions, or ambiguous nucleotides. MAFFT reported ambiguous nucleotide characters in some loci. Alignment accuracy is important because incorrectly aligned nucleotide positions may influence subsequent phylogenetic tree inference.

#### Sources and References

- Class 17: MAFFT multiple sequence alignment tutorial.
- [Fordham Bioinformatics Course Repository](https://github.com/josebarbamontoya/fordham_bioinformatics)
- [MAFFT Official Documentation](https://mafft.cbrc.jp/alignment/software/)
- Katoh, K., & Standley, D. M. (2013). MAFFT multiple sequence alignment software version 7: Improvements in performance and usability. *Molecular Biology and Evolution, 30*(4), 772–780. https://doi.org/10.1093/molbev/mst010
