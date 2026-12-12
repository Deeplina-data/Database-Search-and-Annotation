# Database Search and Protein Annotation
Protein database searching and comparative beta-globin annotation using NCBI BLAST and Python.

## 1. Project Overview

This project focuses on protein database searching and comparative sequence analysis using NCBI BLAST and Python.

Human hemoglobin subunit beta (HBB) was selected as the query protein to identify homologous protein sequences in other primate species. The retrieved sequences were examined based on sequence identity, query coverage, alignment length, and E-value.

The project demonstrates how bioinformatics databases and computational tools can be used to study protein sequence conservation across species.

## 2. Objectives

- Perform protein database searching using NCBI BLAST.
- Identify similar protein sequences across selected primate species.
- Retrieve and examine protein database annotations.
- Compare sequence identity and query coverage.
- Interpret the biological significance of sequence similarities.
- Organise and analyse BLAST results using Python.

## 3. Query Protein Information

| Attribute | Details |
|---|---|
| Protein | Hemoglobin subunit beta |
| Gene | HBB |
| Organism | Homo sapiens |
| UniProt Accession | P68871 |
| Protein Length | 147 amino acids |
| Database | UniProt / NCBI Protein |

## 4. Tools and Technologies

- **NCBI BLAST:** Protein sequence similarity searching.
- **NCBI Protein Database:** Retrieval of protein records and annotations.
- **Python:** Data processing and analysis.
- **Google Colab:** Python execution environment.
- **Pandas:** BLAST result processing and annotation tables.
- **Matplotlib:** Data visualisation.
- **GitHub:** Project documentation and version control.

## 5. Selected Protein Matches

Three protein records were selected for comparative analysis.

| Organism | Accession | Sequence Identity |
|---|---|---:|
| Homo sapiens | NP_000509.1 | 100.00% |
| Gorilla gorilla gorilla | XP_018891709.1 | 99.32% |
| Plecturocebus moloch | ACA53486.1 | 95.238% |

## 6. BLAST Results

The selected protein matches were evaluated using the following parameters:

- Sequence identity
- Alignment length
- Number of mismatches
- E-value
- Bit score
- Query coverage

All three selected alignments had an alignment length of 147 amino acids.

The human reference showed 100% identity, while the Gorilla and Plecturocebus sequences showed 99.32% and 95.238% identity, respectively.

Query coverage was 100% for Human and Gorilla and 97.28% for Plecturocebus.

## 7. Biological Interpretation

The results indicate a high degree of sequence similarity among the selected beta-globin proteins.

The Gorilla sequence showed 99.32% identity with the human query, suggesting substantial conservation of the protein sequence.

The Plecturocebus sequence showed 95.238% identity, indicating additional amino acid differences compared with the human reference.

These observations demonstrate sequence conservation among the selected primate species.

However, sequence similarity alone does not establish functional equivalence or prove evolutionary relationships.

## 8. Project Structure

```text
Database-Search-and-Annotation/
│
├── README.md
│
├── data/
│   └── blast_results.csv
│
└── results/
    ├── protein_annotation.csv
    ├── selected_blast_hits.csv
    ├── protein_identity_comparison.png
    └── biological_interpretation.txt
```

## 9. Output Files

| File | Description |
|---|---|
| blast_results.csv | Original BLAST search results |
| protein_annotation.csv | Comparative protein annotation table |
| selected_blast_hits.csv | Selected BLAST matches and their statistics |
| protein_identity_comparison.png | Visual comparison of sequence identity |
| biological_interpretation.txt | Summary of biological findings |

## 10. Conclusion

This project demonstrates the application of protein database searching and computational analysis to investigate sequence similarity among selected primate species.

The high sequence identity observed across the three beta-globin proteins highlights the conservation of this important protein.

The integration of NCBI BLAST, biological database annotations, Python, and data visualisation provides a practical introduction to bioinformatics research.

## 11. References and Resources

- [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi)
- [NCBI Protein Database](https://www.ncbi.nlm.nih.gov/protein/)
- [UniProt](https://www.uniprot.org/)
- [Biopython Documentation](https://biopython.org/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/)

---

**Project Category:** Bioinformatics | Protein Database Search | Sequence Annotation

**Environment:** Python and Google Colab
