
# Functional Sequence Characterization of a Hypothetical Protein

## Project Description
This project performs computational analysis of a hypothetical protein sequence from Mycobacterium tuberculosis. The workflow includes sequence quality assessment, amino acid composition analysis, homology search using BLAST, and functional annotation based on similarity search results.

---

## Objective
To analyze and predict the possible biological function of a hypothetical protein using bioinformatics tools and sequence homology analysis.

---

## Input Data
Protein sequence is provided in FASTA format.

Location:
data/input_sequence.fasta

---

## Tools and Libraries Used
- Python
- Biopython
- Collections module (Counter)

---

## Methodology

### 1. Sequence Quality Control
- Amino acid composition
- Sequence length validation
- Sequence suitability assessment

Script:
analysis/sequence_qc.py

---

### 2. Homology Search
- BLASTP search using NCBI NR database
- Identification of homologous proteins

---

### 3. Functional Annotation
- Extraction of top BLAST hits
- Protein annotation details
- HSP information

Script:
analysis/homology_analysis.py

---

## Project Structure

Functional_Sequence_Characterization/
│
├── data/
│   └── input_sequence.fasta
│
├── analysis/
│   ├── sequence_qc.py
│   └── homology_analysis.py
│
├── results/
│   ├── qc_summary.txt
│   ├── blast_results.txt
│   └── functional_annotation.txt
│
└── README.md

---

## Installation
Install Biopython:

pip install biopython

---

## How To Run

Navigate to analysis folder:

cd analysis

Run sequence quality analysis:

python sequence_qc.py

Run homology search:

python homology_analysis.py

---

## Output
The scripts provide:
- Amino acid composition details
- Sequence validation results
- BLAST similarity results
- Functional annotation insights

---

## Scientific Interpretation
Based on amino acid composition and homology search results, the protein is predicted to be membrane-associated and may have functional domains related to transport or enzymatic activity.

---

## Author
Vedashree N    
Bioinformatics Project
