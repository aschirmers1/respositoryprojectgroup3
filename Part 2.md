### Part 2: Identify the Loci

BLASTn (Basic Local Alignment Search Tool) was used to identify the gene corresponding to each of the ten loci by comparing nucleotide sequences against annotated reference sequences.

Initially, remote BLASTn searches were attempted against the NCBI nucleotide database. However, these searches experienced substantial delays. As suggested by ChatGPT, a local nucleotide database was constructed using *Mus musculus* RefSeq RNA sequences. Because each locus contained orthologous sequences, the mouse sequence from each locus was selected as the query.

The local database construction and BLASTn searches were adapted from the Class 18 BLAST+ tutorial.

**Note:** Replace `username` with your own Erdos username wherever applicable. All commands are performed within the existing `group_3_project` directory.

#### 1. Download the Mus musculus RefSeq RNA sequences from NCBI

```bash
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/635/GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_rna.fna.gz
```

#### 2. Decompress the downloaded FASTA file

```bash
gunzip GCF_000001635.27_GRCm39_rna.fna.gz
```

#### 3. Create a local nucleotide BLAST database

```bash
/u/erdos/jbarba/public/ncbi-blast-2.17.0+/bin/makeblastdb -in GCF_000001635.27_GRCm39_rna.fna -dbtype nucl -out mouse_rna_db -parse_seqids
```

Parameters:

- `-in`: Specifies the input FASTA file.
- `-dbtype nucl`: Creates a nucleotide database.
- `-out`: Specifies the name of the output database.
- `-parse_seqids`: Parses and indexes the sequence identifiers.

A total of 136,223 sequences were added to the local database.

#### 4. Extract the Mus musculus sequence from each locus

```bash
for i in {21..30}; do
    awk '/^>/{p=($0 ~ /^>Mus_musculus$/)} p' raw_data/locus_${i}.fasta > locus_${i}_mouse.fasta
done
```

The `awk` command identifies the FASTA header corresponding to *Mus musculus* and extracts the associated nucleotide sequence.

#### 5. Verify that each query FASTA file contains one sequence

```bash
grep -c "^>" locus_*_mouse.fasta
```

Each of the ten query files contained one nucleotide sequence.

#### 6. Perform local BLASTn searches for each locus

```bash
for i in {21..30}; do
    echo "Running locus ${i}"
    /u/erdos/jbarba/public/ncbi-blast-2.17.0+/bin/blastn -query locus_${i}_mouse.fasta -db mouse_rna_db -task blastn -max_target_seqs 5 -out locus_${i}_blastout.txt
done
```

Parameters:

- `-query`: Specifies the input nucleotide sequence.
- `-db`: Specifies the local nucleotide database.
- `-task blastn`: Performs a standard nucleotide BLAST search.
- `-max_target_seqs 5`: Limits the number of reported target sequences to five.
- `-out`: Specifies the output filename.

#### 7. Verify that all ten BLAST output files were generated

```bash
ls -lh locus_*_blastout.txt
```

#### 8. Extract and report the matching gene names for each locus

```bash
for i in {21..30}; do
    echo "Locus ${i}"
    grep "^>" locus_${i}_blastout.txt
done | tee blast_gene_matches.txt
```

The `grep` command extracts the matching reference sequence descriptions, while `tee` displays the results in the Terminal and saves them to a text file.

#### 9. Extract and report sequence lengths, bit scores, E-values, and sequence identities

```bash
for i in {21..30}; do
    echo "Locus ${i}"
    grep -E "Length=|Score =|Expect =|Identities =" locus_${i}_blastout.txt | head -n 10
done | tee blast_alignment_statistics.txt
```

#### 10. Examine the saved BLAST results

```bash
cat blast_gene_matches.txt
cat blast_alignment_statistics.txt
```

#### Results

All ten loci were successfully matched to annotated mouse genes. The highest-scoring individual alignment segments had nucleotide sequence identities ranging from 95% to 100%, with E-values reported as 0.0.

| Locus | Gene | Gene name | Biological function |
|---|---|---|---|
| 21 | *Il12b* | Interleukin 12B | Regulation of immune responses |
| 22 | *Rubcnl* | Rubicon-like autophagy enhancer | Regulation of autophagy |
| 23 | *Rnf111* | Ring finger protein 111 | Protein ubiquitination and regulation |
| 24 | *Sos1* | SOS Ras/Rac guanine nucleotide exchange factor 1 | Ras-mediated intracellular signaling |
| 25 | *Col4a3* | Collagen type IV alpha 3 chain | Structural component of basement membranes |
| 26 | *Otof* | Otoferlin | Neurotransmitter release in auditory hair cells |
| 27 | *Akap6* | A-kinase anchoring protein 6 | Organization of intracellular signaling |
| 28 | *Igsf10* | Immunoglobulin superfamily member 10 | Neuronal migration during development |
| 29 | *Pcnt* | Pericentrin | Centrosome organization and mitotic spindle formation |
| 30 | *Dmxl1* | Dmx-like 1 | V-ATPase assembly and organelle acidification |

The identified genes participate in diverse biological processes, including immune responses, intracellular signaling, cellular organization, autophagy, and sensory function.

#### BLAST Alignment Statistics

| Locus | Top-hit accession | Sequence identity (%) | Bit score | E-value |
|---|---|---:|---:|---:|
| 21 | NM_001303244.1 | 95 | 1,603 | 0.0 |
| 22 | XM_011245078.4 | 98 | 3,346 | 0.0 |
| 23 | XM_006511578.5 | 100 | 5,351 | 0.0 |
| 24 | NM_009231.2 | 100 | 7,137 | 0.0 |
| 25 | NM_007734.3 | 99 | 8,989 | 0.0 |
| 26 | XM_017321185.2 | 99 | 10,789 | 0.0 |
| 27 | XM_030246699.2 | 99 | 10,357 | 0.0 |
| 28 | XM_036163102.1 | 100 | 6,368 | 0.0 |
| 29 | XM_011243383.4 | 99 | 4,250 | 0.0 |
| 30 | NM_001081371.2 | 99 | 16,152 | 0.0 |

The high sequence identities and extremely small E-values support the identification of the ten loci.

#### Alternative Tools

Alternative sequence similarity search tools include MegaBLAST, FASTA, and BLAT.

#### Limitations

BLAST identifies sequence similarity rather than directly establishing orthology or biological function. Additionally, the local database was restricted to annotated mouse RNA sequences, limiting the identification of sequences absent from the reference transcriptome.

The reported sequence identities and bit scores correspond to the highest-scoring individual alignment segments rather than necessarily the entire query sequence. Several loci produced multiple high-scoring alignment segments. E-values reported as 0.0 represent extremely small values rather than exact zeros.

#### Challenges

Initial remote BLAST searches against the NCBI nucleotide database experienced substantial delays and were terminated before completion. This issue was resolved by constructing a local mouse RefSeq RNA database and extracting one mouse sequence from each locus. This approach successfully identified all ten loci while avoiding dependence on remote BLAST servers.

#### Sources and References

- Class 18: BLAST+ tutorial.
- [Fordham Bioinformatics Course Repository](https://github.com/josebarbamontoya/fordham_bioinformatics)
- [NCBI Mus musculus RefSeq Assembly – GRCm39](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000001635.27/)
- [NCBI RefSeq RNA FASTA File](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/635/GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_rna.fna.gz)
- [NCBI BLAST+ Documentation](https://www.ncbi.nlm.nih.gov/books/NBK279690/)
- [NCBI Gene Database](https://www.ncbi.nlm.nih.gov/gene/)
- Camacho, C., et al. (2009). BLAST+: Architecture and applications. *BMC Bioinformatics, 10*, 421. https://doi.org/10.1186/1471-2105-10-421
