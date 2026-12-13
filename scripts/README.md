# BLAST search

I ran a tBLASTn with the following parameters

|  |  |
|----|----|
| **BLAST type** | **tBLASTn** |
| Query sequence | Human aldolase B (NP_000026.2) |
| Database | Transcriptome Shotgun Assembly |
| Limit by Organism | Thaliacea (taxid:30304) |
| Matrix | BLOSUM62 |
| Gap costs | 11 Extension 1 |
| Expected Threshold | 0.05 |
| Top Hit | Salpa thompsoni isolate RO-2025a Sato637_TRINITY_DN902_c0_g1_i3.p1, transcribed RNA sequence |
| Max Score | 448 |
| Query Cover | 98% |
| E-value | 1e-55 |
| %identity | 62.29% |

I then opened the nucleotide record related to this hit, GKHU01010109.1and examined its possible reading frames with ORF Finder. The Open Reading Frame with the highest amino acid sequence was ORF7 with 361 amino acids.

I did a protein blast (BLASTp) with the following parameters:

|  |  |
|----|----|
| BLAST Type | BLASTp |
| Query Sequence | ORF7 |
| Database | Non redundant protein sequences (nr) |
| Matrix | BLOSUM62 |
| Gap Costs | Existence: 11 Extension:1 |
| Expect threshold | 0.05 |
| Top Hit | fructose-bisphosphate aldolase B-like \[Thalia democratica\] |
| Max Score | 576 |
| Query Cover | 100% |
| E-value | 0 |
| \% identity | 75.14% |

# Multiple Sequence Alignment

For the MSA step I ran a standard BLASTp search using the following parameters:\

|                      |                                    |
|----------------------|------------------------------------|
| **BLAST Type**       | **BLASTp**                         |
| **Query Sequence**   | **Human aldolase B (NP_000026.2)** |
| **Database**         | **ClusteredNR (clustered_nr)**     |
| **Matrix**           | **BLOSUM62**                       |
| **Gap Costs**        | **Existence: 11 Extension:1**      |
| **Expect threshold** | **0.05**                           |

I then selected a variety of organisms form the results, copied their FASTA sequences and pasted them into the ClustalOmega (MUSCLE) tool using mostly the default parameters with the only change being the output format: PEARSON/FASTA

|  |  |  |
|----------------------------|------------------|--------------------------|
| **Species** | **Accession** | **Sequence length (amino acid)** |
| **Salpa thompsoni isolate** | GKHU01010109.1 |  361 aa |
| **Homo sapiens (Human)** | NP_000026.2 |  364 aa |
| **Pongo abelii (Orangutan)** | NP_001127166.1 |  364 aa |
| **Mus musculus (Mouse)** | NP_659152.1 |  364 aa |
| **Chelonia Mydas (Sea turtle)** | KAI5942097.1 |  411 aa |
| **Liasis olivaceus (Olive python)** | KAM6472920.1 |  364 aa |
| **Tinamus guttatus (Tinamou)** | KGL80529.1 |  370 aa |
| **Danio rerio (Zebrafish)** | NP_919348.4 |  364 aa |

The output can be found in the data/ folder.

# Phylogenetic Tree

| Tool Used          | MEGA12                |
|--------------------|-----------------------|
| Tree type          | Neighbor joining tree |
| Statistical method | Neighbor Joining      |
| Test for Phylogeny | Adaptive Bootstrap    |
| Substitution Model | JTT model             |
| Rates among sites  | Uniform               |
| Gaps               | Complete deletion     |

Phylogenetic tree can be found in tree/ folder

# Structure Prediction

Tool Used: AlphaFold

Sequences used: Human_ALDOB.fasta and Salpa_thompsoni.fasta found in the data/ folder

| Protein Structure                        | Average pLDDT value |
|------------------------------------------|---------------------|
| AlphaFold-predicted monomer (Top result) | 96                  |
| Human aldolase B model                   | 96                  |

Both AlphaFold-predicted monomer and the experimental human ALDOB structure contain **lysine at position 230 (K230)**, which indicates conservation of an important catalytic residue.