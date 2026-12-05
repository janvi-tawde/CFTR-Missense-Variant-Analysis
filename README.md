# Integrative Computational Analysis of Selected CFTR Missense Variants

## Project Overview

This independent bioinformatics project investigates five selected missense variants of the **CFTR (Cystic Fibrosis Transmembrane Conductance Regulator)** gene in the context of cystic fibrosis.

The study integrates publicly available genetic and protein databases with computational prediction tools to explore the potential functional effects of selected CFTR variants classified as Variants of Uncertain Significance (VUS) in ClinVar.

The analysis combines variant annotation, protein function prediction, population frequency investigation, and protein-level interpretation to compare the available computational evidence.

## Objectives

- Identify five selected CFTR missense variants using ClinVar.
- Investigate predicted protein effects using PolyPhen-2 and SIFT.
- Examine population allele frequency information using gnomAD.
- Explore protein features and functional annotations using UniProt.
- Integrate and compare computational evidence across the selected variants.

## Variants Analysed

Five selected CFTR missense variants were included in this study.

| Variant | Coding DNA change | Protein change |
|---|---|---|
| S4L | c.11C>T | p.Ser4Leu |
| S10T | c.29G>C | p.Ser10Thr |
| R31L | c.92G>T | p.Arg31Leu |
| Q39H | c.117A>C | p.Gln39His |
| D58V | c.173A>T | p.Asp58Val |

## Tools and Databases

| Tool / Database | Application |
|---|---|
| ClinVar | Variant identification and clinical significance annotation |
| PolyPhen-2 | Prediction of potential effects of amino acid substitutions on protein function |
| SIFT | Prediction of whether amino acid substitutions may affect protein function |
| gnomAD | Investigation of population allele frequency information |
| UniProt | Protein sequence, functional features, and annotation |

## Methodology

1. Selected five CFTR missense variants classified as VUS in ClinVar.
2. Collected variant identifiers, nucleotide changes, protein changes, and clinical significance annotations.
3. Evaluated predicted protein effects using PolyPhen-2.
4. Investigated functional impact predictions using SIFT.
5. Examined population frequency information using gnomAD.
6. Reviewed CFTR protein features and functional annotations using UniProt.
7. Compared and integrated the available computational evidence for each variant.

## Key Findings

The analysis demonstrated variation in computational predictions among the five selected CFTR missense variants.

D58V emerged as the strongest computational candidate for further investigation because PolyPhen-2 and SIFT both indicated a potentially damaging effect.

Other variants showed differing levels of agreement between prediction tools, highlighting the importance of interpreting computational results together rather than relying on a single prediction.

These findings do not establish clinical pathogenicity or confirm a causal relationship with cystic fibrosis.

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

- (report/CFTR_Missense_Variants_In_Silico_Analysis_Final.pdf)
- date/CFTR_Variant_Analysis.xlsx
- [Editable Research Report (DOCX)](report/CFTR_Missense_Variants_In_Silico_Analysis_Final.docx)
- [CFTR Variant Analysis Dataset (Excel)](data/CFTR_Variant_Analysis.xlsx)

## Limitations

- The analysis was restricted to five selected CFTR missense variants.
- Computational prediction tools provide estimates and may produce conflicting results.
- Prediction scores should not be interpreted as definitive evidence of pathogenicity.
- Population frequency data may be unavailable for individual variants.
- Computational findings require further evaluation using experimental and clinical evidence.
- This project is intended for educational and portfolio purposes and does not constitute clinical interpretation, diagnosis, or clinical variant reclassification.

## Learning Outcomes

This project provided practical experience in:

- Exploring public genetic and protein databases.
- Identifying and annotating genetic variants.
- Interpreting missense variant predictions.
- Investigating population allele frequency data.
- Examining protein-level functional annotations.
- Integrating evidence from multiple bioinformatics resources.
- Presenting computational findings in a structured research report.

## References and Resources

- [ClinVar – NCBI](https://www.ncbi.nlm.nih.gov/clinvar/)
- [PolyPhen-2](http://genetics.bwh.harvard.edu/pph2/)
- [SIFT](https://sift.bii.a-star.edu.sg/)
- [gnomAD](https://gnomad.broadinstitute.org/)
- [UniProt](https://www.uniprot.org/)

---

**Project Type:** Independent Bioinformatics Side Project  
**Research Area:** Computational Genetics and Variant Analysis  
**Gene:** CFTR  
**Disease Context:** Cystic Fibrosis
