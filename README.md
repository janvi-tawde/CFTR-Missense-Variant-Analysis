# Integrative Computational Analysis of Selected CFTR Missense Variants

## Project Overview

This project presents an educational bioinformatics analysis of five selected missense variants of the **CFTR (Cystic Fibrosis Transmembrane Conductance Regulator)** gene associated with cystic fibrosis.

The study integrates publicly available genetic and protein databases with computational prediction tools to explore the potential functional impact of selected variants classified as Variants of Uncertain Significance (VUS).

## Objectives

- Identify selected CFTR missense variants using ClinVar.
- Investigate predicted protein-level effects using PolyPhen-2 and SIFT.
- Explore population allele frequency information using gnomAD.
- Examine protein features and functional context using UniProt.
- Compare computational evidence across the selected variants.

## Variants Analysed

Five selected CFTR missense variants were investigated:

- S4L
- S10T
- R31L
- Q39H
- D58V

## Tools and Databases

| Tool / Database | Purpose |
|---|---|
| ClinVar | Variant identification and clinical significance |
| PolyPhen-2 | Prediction of potential protein damage |
| SIFT | Prediction of functional effects of amino acid substitutions |
| gnomAD | Population allele frequency information |
| UniProt | Protein sequence and functional annotation |

## Methodology

1. Selected five CFTR missense variants from ClinVar.
2. Collected variant information and clinical significance annotations.
3. Evaluated predicted effects using PolyPhen-2.
4. Examined functional impact predictions using SIFT.
5. Investigated population frequency data using gnomAD.
6. Reviewed protein features and functional regions using UniProt.
7. Integrated the findings for comparative interpretation.

## Key Findings

The computational analysis identified differences in predicted effects among the five selected variants.

D58V emerged as the strongest computational candidate for further investigation based on the combined prediction results obtained in this study.

These findings represent computational predictions and do not establish clinical pathogenicity.

## Repository Structure

```text
CFTR-Missense-Variant-Analysis/
│
├── README.md
│
├── report/
│   ├── README.md
│   ├── CFTR_Missense_Variants_In_Silico_Analysis_Final.pdf
│   └── CFTR_Missense_Variants_In_Silico_Analysis_Final.docx
│
└── data/
    ├── README.md
    └── CFTR_Variant_Analysis.xlsx
```

## Project Files

- [Final Research Report (PDF)](report/CFTR_Missense_Variants_In_Silico_Analysis_Final.pdf)
- [Editable Research Report (DOCX)](report/CFTR_Missense_Variants_In_Silico_Analysis_Final.docx)
- [Variant Analysis Dataset (Excel)](data/CFTR_Variant_Analysis.xlsx)

## Limitations

- Only five selected CFTR missense variants were analysed.
- Computational prediction tools have inherent limitations.
- Predictions do not independently establish pathogenicity.
- Experimental validation and clinical evidence are required for definitive interpretation.
- This project is intended for educational and portfolio purposes, not clinical diagnosis or variant reclassification.

## Learning Outcomes

This project provided practical experience in:

- Public genetic database exploration.
- Variant annotation and interpretation.
- Protein-level functional analysis.
- Comparative computational analysis.
- Integrating evidence from multiple bioinformatics resources.

## References and Resources

- [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/)
- [PolyPhen-2](http://genetics.bwh.harvard.edu/pph2/)
- [SIFT](https://sift.bii.a-star.edu.sg/)
- [gnomAD](https://gnomad.broadinstitute.org/)
- [UniProt](https://www.uniprot.org/)

---

**Project Type:** Independent Bioinformatics Side Project  
**Research Area:** Computational Genetics and Variant Analysis  
**Gene:** CFTR  
**Disease Context:** Cystic Fibrosis
