### Part 1: Download the Data

The dataset was obtained from the Group 3 project directory in the course GitHub repository. It consisted of ten FASTA files (locus_21.fasta through locus_30.fasta), each containing unaligned orthologous nucleotide sequences from ten mammalian species. Each FASTA entry contained a header beginning with `>` followed by the scientific name of the species and its corresponding nucleotide sequence.

#### 1. Create a directory for the project

```bash
mkdir -p ~/group_3_project
cd ~/group_3_project
mkdir -p raw_data
```

#### 2. Download all ten loci using wget within a Bash for loop

```bash
for i in {21..30}; do
    wget -P raw_data https://raw.githubusercontent.com/josebarbamontoya/fordham_bioinformatics/main/project_repository/group_3/locus_${i}.fasta
done
```

#### 3. Verify that all ten FASTA files were downloaded

```bash
ls raw_data
```

#### 4. Examine the contents of each FASTA file

```bash
for file in raw_data/*.fasta; do
    echo "$file"
    head -n 20 "$file"
done
```

#### Results

Ten FASTA files containing a total of 100 nucleotide sequences were successfully downloaded.

| Scientific name | Common name |
|---|---|
| *Canis familiaris* | Domestic dog |
| *Tursiops truncatus* | Bottlenose dolphin |
| *Myotis brandtii* | Brandt's bat |
| *Mus musculus* | House mouse |
| *Tupaia belangeri* | Northern treeshrew |
| *Pongo abelii* | Sumatran orangutan |
| *Dasypus novemcinctus* | Nine-banded armadillo |
| *Loxodonta africana* | African bush elephant |
| *Monodelphis domestica* | Gray short-tailed opossum |
| *Ornithorhynchus anatinus* | Platypus |

The dataset represents three major mammalian lineages: placental mammals, marsupials, and monotremes. The platypus was selected as the outgroup for subsequent phylogenetic analyses.
