### Part 2: Identify the Loci

BLASTn (Basic Local Alignment Search Tool) was used to identify the gene corresponding to each of the ten loci by comparing nucleotide sequences against annotated reference sequences.

Initially, remote BLASTn searches were attempted against the NCBI nucleotide database. However, these searches experienced substantial delays. As suggested by ChatGPT, a local nucleotide database was constructed using *Mus musculus* RefSeq RNA sequences. A local nucleotide database containing Mus musculus RefSeq RNA sequences was constructed to reduce the search space and improve computational efficiency. This approach also eliminated dependence on NCBI's remote servers, avoiding potential delays associated with server traffic and request queues. Because each locus contained orthologous sequences, the mouse sequence from each locus was selected as the query.

The local database construction and BLASTn searches were adapted from the Class 18 BLAST+ tutorial.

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


#### 4. Extract the Mus musculus sequence from each locus

```bash
for i in {21..30}; do
    awk '/^>/{p=($0 ~ /^>Mus_musculus$/)} p' raw_data/locus_${i}.fasta > locus_${i}_mouse.fasta
done
```

#### 5. Perform local BLASTn searches for each locus

```bash
for i in {21..30}; do
    echo "Running locus ${i}"
    /u/erdos/jbarba/public/ncbi-blast-2.17.0+/bin/blastn -query locus_${i}_mouse.fasta -db mouse_rna_db -task blastn -max_target_seqs 5 -out locus_${i}_blastout.txt
done
```


#### 6. Report the matching gene names for each locus

```bash
for i in {21..30}; do
    echo "Locus ${i}"
    grep "^>" locus_${i}_blastout.txt
done
```

This command displays the five matching reference sequence descriptions reported by BLAST for each locus.

#### 7. Report sequence lengths, bit scores, E-values, and sequence identities

```bash
for i in {21..30}; do
    echo "Locus ${i}"
    grep -E "Length=|Score =|Expect =|Identities =" locus_${i}_blastout.txt | head -n 10
done
```

#### Results

All ten loci were successfully matched to annotated mouse genes. The highest-scoring individual alignment segments had nucleotide sequence identities ranging from 95% to 100%, with E-values reported as 0.0.

The following locus table summarizes the identified genes, their corresponding top-hit NCBI accession numbers, and their biological functions.

| Locus | Gene | Top-hit accession | Gene name | Biological function |
|---|---|---|---|---|
| 21 | [*Il12b*](https://www.ncbi.nlm.nih.gov/gene/16160) | NM_001303244.1 | Interleukin 12B | Regulation of immune responses |
| 22 | [*Rubcnl*](https://www.ncbi.nlm.nih.gov/gene/271221) | XM_011245078.4 | RUN and cysteine rich domain containing beclin 1 interacting protein like | Regulation of autophagy |
| 23 | [*Rnf111*](https://www.ncbi.nlm.nih.gov/gene/93836) | XM_006511578.5 | Ring finger protein 111 | Protein ubiquitination |
| 24 | [*Sos1*](https://www.ncbi.nlm.nih.gov/gene/20662) | NM_009231.2 | SOS Ras/Rac guanine nucleotide exchange factor 1 | Ras-mediated intracellular signaling |
| 25 | [*Col4a3*](https://www.ncbi.nlm.nih.gov/gene/12828) | NM_007734.3 | Collagen type IV alpha 3 chain | Structural component of basement membranes |
| 26 | [*Otof*](https://www.ncbi.nlm.nih.gov/gene/83762) | XM_017321185.2 | Otoferlin | Neurotransmitter release in auditory hair cells |
| 27 | [*Akap6*](https://www.ncbi.nlm.nih.gov/gene/238161) | XM_030246699.2 | A kinase anchor protein 6 | Organization of intracellular signaling |
| 28 | [*Igsf10*](https://www.ncbi.nlm.nih.gov/gene/242050) | XM_036163102.1 | Immunoglobulin superfamily member 10 | Implicated in neuronal migration during development |
| 29 | [*Pcnt*](https://www.ncbi.nlm.nih.gov/gene/18541) | XM_011243383.4 | Pericentrin | Centrosome organization and mitotic spindle formation |
| 30 | [*Dmxl1*](https://www.ncbi.nlm.nih.gov/gene/240283) | NM_001081371.2 | Dmx-like 1 | V-ATPase assembly and organelle acidification |

*Gene identities and accession numbers were obtained from BLASTn results. Biological function descriptions are supplemented by reference gene annotations, linked through each gene symbol.*

#### BLAST Alignment Statistics

| Locus | Sequence identity (%) | Bit score | E-value |
|---|---:|---:|---:|
| 21 | 95 | 1,603 | 0.0 |
| 22 | 98 | 3,346 | 0.0 |
| 23 | 100 | 5,351 | 0.0 |
| 24 | 100 | 7,137 | 0.0 |
| 25 | 99 | 8,989 | 0.0 |
| 26 | 99 | 10,789 | 0.0 |
| 27 | 99 | 10,357 | 0.0 |
| 28 | 100 | 6,368 | 0.0 |
| 29 | 99 | 4,250 | 0.0 |
| 30 | 99 | 16,152 | 0.0 |

The high sequence identities, high bit scores, and extremely small E-values support the identification of all ten loci.

#### Alternative Tools

Alternative sequence similarity search tools include MegaBLAST, FASTA, and BLAT.

#### Limitations

BLAST identifies sequence similarity rather than directly establishing orthology or biological function. The local database was restricted to annotated mouse RNA sequences, limiting the identification of sequences absent from the reference transcriptome. Reported sequence identities and bit scores represent individual alignment segments rather than necessarily the entire query sequence.

#### Challenges

Initial remote BLAST searches experienced substantial delays and were terminated before completion. Constructing a local mouse RefSeq RNA database and extracting one mouse sequence from each locus resolved this issue.

#### Sources and References

**Data and Software Sources**

- [Fordham Bioinformatics Course Repository](https://github.com/josebarbamontoya/fordham_bioinformatics)- Class 18 Tutorial 
- [NCBI Mus musculus RefSeq Assembly – GRCm39](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000001635.27/)
- [NCBI RefSeq RNA FASTA File](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/635/GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_rna.fna.gz)
- [NCBI BLAST+ Documentation](https://www.ncbi.nlm.nih.gov/books/NBK279690/)

**Biological Function Sources – NCBI Gene (Mus musculus)**

- Locus 21: [Il12b – Interleukin 12B](https://www.ncbi.nlm.nih.gov/gene/16160)
- Locus 22: [Rubcnl – Rubicon-like autophagy enhancer](https://www.ncbi.nlm.nih.gov/gene/271221)
- Locus 23: [Rnf111 – Ring finger protein 111](https://www.ncbi.nlm.nih.gov/gene/93836)
- Locus 24: [Sos1 – SOS Ras/Rac guanine nucleotide exchange factor 1](https://www.ncbi.nlm.nih.gov/gene/20662)
- Locus 25: [Col4a3 – Collagen type IV alpha 3](https://www.ncbi.nlm.nih.gov/gene/12828)
- Locus 26: [Otof – Otoferlin](https://www.ncbi.nlm.nih.gov/gene/83762)
- Locus 27: [Akap6 – A kinase anchor protein 6](https://www.ncbi.nlm.nih.gov/gene/238161)
- Locus 28: [Igsf10 – Immunoglobulin superfamily member 10](https://www.ncbi.nlm.nih.gov/gene/242050)
- Locus 29: [Pcnt – Pericentrin](https://www.ncbi.nlm.nih.gov/gene/18541)
- Locus 30: [Dmxl1 – Dmx-like 1](https://www.ncbi.nlm.nih.gov/gene/240283)
