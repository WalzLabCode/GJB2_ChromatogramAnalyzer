[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/WalzLabCode/GJB2_ChromatogramAnalyzer/blob/main/GJB2_Sanger_Chromatogram_Analyzer.ipynb)
# GJB2 Sanger Chromatogram Analyzer

## Overview

A Python-based bioinformatics tool designed for the analysis and visualization of Sanger sequencing data targeting the human *GJB2* gene.

The tool provides an accessible workflow for preliminary variant screening, sequence alignment, sequencing quality assessment, and high-resolution chromatogram generation for scientific research and publications.

## Features

- Simultaneous analysis of multiple `.ab1` files.
- Integrated *GJB2* reference transcript (NM_004004.6).
- Automatic forward and reverse read orientation detection.
- Identification of candidate substitutions, insertions, deletions, and secondary peaks.
- Sequencing quality assessment.
- Chromatogram visualization using coding DNA coordinates.
- Customizable regions of interest and high-resolution figure export.

## Getting started

The program runs directly in Google Colab and requires no local software installation.

1. Open the Jupyter notebook in Google Colab.
2. Run the dependency installation cell.
3. Upload one or multiple `.ab1` sequencing files.
4. Execute the automated analysis.
5. Optionally, generate custom chromatograms for specific coding nucleotide positions.

## Output files

The automated analysis generates a ZIP archive containing the following files for each sample:

| File | Description |
|---|---|
| `candidate_variants.csv` | Candidate sequence alterations and secondary fluorescence peaks. |
| `prioritized_signals.csv` | Filtered candidate signals for manual inspection. |
| `sequence_alignment.txt` | Pairwise alignment against the reference sequence. |
| `chromatogram_report.pdf` | Chromatogram report displaying regions of interest. |

Individual chromatograms can also be exported as high-resolution PNG images (300 dpi), with customizable flanking regions.

## Dependencies

- Biopython
- NumPy
- Pandas
- Matplotlib

## Intended use and limitations

This software is intended for research purposes and preliminary variant screening. Candidate variants and alignment-based coding coordinates require manual verification, particularly in regions containing heterozygous insertions or deletions.

The software has not been clinically validated and is not intended for diagnostic use.

## Author and affiliation

Developed by **Marina Conrad**.

Biomedical Engineering  
Faculty of Engineering  
Universidad Austral, Argentina
