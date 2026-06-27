# Molecular Phylogenetic Analysis of Gene Sequences Using MEGA (Alignment and Tree Construction)

## Project Overview

This project compares the **TP53 gene sequences** from four different species using **MEGA software**. Multiple sequence alignment and phylogenetic tree construction were performed to study the evolutionary relationships among the selected organisms.

---

## Objective

- Compare TP53 gene sequences from different species.
- Perform multiple sequence alignment.
- Construct a phylogenetic tree using the Neighbor-Joining method.
- Analyze the evolutionary relationships among the sequences.

---

## Organisms and Sequence IDs

| Organism | Gene | NCBI Accession ID |
|----------|------|-------------------|
| Human (*Homo sapiens*) | TP53 | NM_000546.6 |
| Mouse (*Mus musculus*) | TP53 | NM_011640.4 |
| Rat (*Rattus norvegicus*) | TP53 | NM_030989.4 |
| Chimpanzee (*Pan troglodytes*) | TP53 | XM_016931470.3 |

---

## Files

### Sequence Files
- human_tp53.fasta
- mouse_tp53.fasta
- rat_tp53.fasta
- chimp_tp53.fasta

### Alignment Files
- tp53_alignment.fa
- tp53_alignment.aln-clustal_num
- sequence_alignment(1).mas
- alignment using clustal

### Phylogenetic Tree Files
- phylogenetic_tree.mtsx
- phylogenetic_tree.pdf

---

## Software Used

- MEGA (Molecular Evolutionary Genetics Analysis)
- NCBI Gene Database
- ClustalW
- Clustal Omega

---

## Methodology

1. Download TP53 gene sequences from NCBI.
2. Save sequences in FASTA format.
3. Merge all sequences into a single FASTA file.
4. Import the file into MEGA.
5. Perform Multiple Sequence Alignment.
6. Construct a Neighbor-Joining phylogenetic tree with bootstrap analysis.
7. Interpret the evolutionary relationships.

---

## Results

The phylogenetic analysis showed evolutionary relationships among the TP53 gene sequences of human, chimpanzee, mouse, and rat. Human and chimpanzee sequences clustered more closely, while mouse and rat formed another closely related group, reflecting their evolutionary relationships.

---

## Repository Structure

```text
Molecular-Phylogenetic-Analysis/
│
├── sequences/
│   ├── human_tp53.fasta
│   ├── mouse_tp53.fasta
│   ├── rat_tp53.fasta
│   └── chimp_tp53.fasta
│
├── alignment/
│   ├── tp53_alignment.fa
│   ├── tp53_alignment.aln-clustal_num
│   ├── sequence_alignment(1).mas
│   └── alignment_using_clustal
│
├── phylogenetic_tree/
│   ├── phylogenetic_tree.mtsx
│   └── phylogenetic_tree.pdf
│
└── README.md
```

---

## Author

**Usha Sri Vanga**

---

## Keywords

TP53, MEGA, Multiple Sequence Alignment, ClustalW, Clustal Omega, Phylogenetic Analysis, Bioinformatics, Evolutionary Analysis
