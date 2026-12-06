### Part 1: Download the Data

The dataset was obtained from the Group 3 project directory in the course GitHub repository. It consisted of ten FASTA files (`locus_21.fasta` through `locus_30.fasta`), each containing unaligned orthologous nucleotide sequences from ten mammalian species. Each FASTA entry contained a header beginning with `>` followed by the scientific name of the species and its corresponding nucleotide sequence.

#### 1. Connect to the remote Erdos server using SSH

Replace `username` with your own Erdos username.

```bash
ssh username@erdos.dsm.fordham.edu
```

#### 2. Create a directory for the project

```bash
mkdir -p ~/group_3_project
cd ~/group_3_project
mkdir -p raw_data
```

#### 3. Download all ten loci using wget within a Bash for loop

```bash
for i in {21..30}; do
    wget -P raw_data https://raw.githubusercontent.com/josebarbamontoya/fordham_bioinformatics/main/project_repository/group_3/locus_${i}.fasta
done
```

#### 4. Verify that all ten FASTA files were downloaded

```bash
ls raw_data
```

#### 5. Examine the contents of each FASTA file

```bash
for file in raw_data/*.fasta; do
    echo "$file"
    head -n 20 "$file"
done
```

#### Results

Ten FASTA files (`locus_21.fasta` through `locus_30.fasta`) were successfully downloaded from the course GitHub repository. Each file contained unaligned orthologous nucleotide sequences from ten mammalian species. The files followed the standard FASTA format, with each sequence preceded by a header beginning with `>` and containing the scientific name of the species.

#### Sources and References

- [Fordham Bioinformatics Course Repository – Group 3 Dataset](https://github.com/josebarbamontoya/fordham_bioinformatics/tree/main/project_repository/group_3)
