# Aldolase B: Find-a-Gene analysis in Thalia democratica

BIFX-550 Computational Functional Genomics, Hood College, Fall 2026
Author: Kwesi Kumi (KKUMI-303)

## Summary
I started with a protien that plays in key role in the breakdown of fructose in humans: Fructose bisphosphate aldolase B. The novel candidate that I found was in then organsim Salpa Thompsoni. It had a similar amino acid length with Human fructose bisphosphate aldolase B and a BLASTp search against nr gave a top hit of a fructose aldolase B-like protein in another organism: Thalia democratica.


| Item | Value |
|---|---|
| Starting protein | Fructose bisphosphate aldolase B |
| Starting species | Homo sapiens |
| Starting accession | NP_000026.2 |
| Novel candidate | Fructose bisphosphate aldolase B-like |
| Source organism | Salpa Thompsoni |
| Source nucleotide record | GKOU01013279.1 |
| Novelty evidence | BLASTp top hit in nr: Thalia democratica, 75.14% identity, E-value = 0.0 |

## Repository structure

```
.
├── README.md           project summary (this file)
├── data/               sequences in FASTA format, alignment file
├── tree/               phylogenetic tree files and images
├── structure/          structure prediction images 
└── report/             bifx550c written report (Word)
```

## Workflow

| Step | Task | Tool |
|---|---|---|
| 1 | Choose a starting protein | UniProt or NCBI Protein | 
| 2 | Search for a candidate novel gene | tBLASTn against TSA | 
| 3 | Retrieve and translate the ORF | GenBank record, ORF translation |
| 4 | Confirm novelty | BLASTp against nr | 
| 5 | Multiple sequence alignment | Clustal Omega | 
| 6 | Phylogenetic tree | MEGA | 
| 7 | Structure prediction and comparison | AlphaFold |
| 8 | Discussion | `report/` |
| 9 | Reproducibility | `scripts/` |


## Key results

### Novelty

The TBLASTn search with a limit by organism class of Thaliacea gave a tunicate as it top hit: Salpa Thompsoni. Novelty was confirmed when a BLASTp search against nr was done giving a top hit of Thalia democratica

### Alignment and phylogeny

There was a conserved region that was observed between approximately 130-180aa position for all the clustered organisms. The phylogenetic tree supported the evolutionary relatedness of the selected aldolase-like proteins. The clustering of closely related organisms, particularly humans and orangutans, is consistent with established evolutionary relationships.

### Structure

3D structure showed visual similarities between the predicted model and the human aldolase B model. There were a few structures that were missing in the predicted model that were present in the human model.

## Limitations and next steps

One limitation was then unsusal misaligned sequences found in the MSA results. 
Next steps would be to investigate organisms with misaligned sequences or replace them entirely. Another next step is using another 3D model prediction tool to further investigate if the predicted model had other active sites, similar to the human aldolase B model, which when mutated could affect the catalytic activity of the protein.

## Use of AI tools

OpenAI was used in the creation of the Final Report file

## References

Wang G. The Network Basis for the Structural Thermostability and the Functional Thermoactivity of Aldolase B. Molecules. 2023 Feb 15;28(4):1850. doi: 10.3390/molecules28041850. PMID: 36838836; PMCID: PMC9959246.

Altschul, Stephen F., et al. “Basic Local Alignment Search Tool.” Journal of Molecular Biology, vol. 215, no. 3, 1990, pp. 403–410. https://doi.org/10.1016/S0022-2836(05)80360-2.

Li Z, Fan X, Gao F, Pan S, Ma X, Cheng H, Nakatsukasa H, Zhang W, Zhang D. Fructose metabolism and its roles in metabolic diseases, inflammatory diseases, and cancer. Mol Biomed. 2025 Jun 23;6(1):43. doi: 10.1186/s43556-025-00287-2. PMID: 40549205; PMCID: PMC12185857.
