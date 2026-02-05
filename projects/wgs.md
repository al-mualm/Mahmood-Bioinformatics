# WGS and Pathogen Genomics

## Overview
End-to-end whole genome sequencing analysis for plants, bacteria, and viruses, from raw reads through variant interpretation and publication-ready figures.

## Selected Projects
- National Iraqi Date Palm Whole Genome Project (Phoenix dactylifera, Barhi and Zahdi)
  - Illumina PE150 WGS data handling (about 67M reads per sample)
  - QC and preprocessing (FastQC, MultiQC)
  - Reference genome handling and assembly attempts (NCBI assemblies, MEGAHIT)
  - Metadata design for SRA, BioProject, and BioSample submissions
  - National-scale genomics justification and documentation

- Escherichia coli O157:H7 WGS
  - End-to-end pipeline: BWA alignment, bcftools variant calling
  - Assembly evaluation (QUAST) and annotation (Prokka)
  - Virulence and AMR gene detection (ABRicate, VFDB)
  - Publication-ready tables and figures

- Salmonella Gallinarum WGS (multiple isolates)
  - FASTQ restructuring and Illumina header normalization
  - QC and trimming (fastp)
  - Comparative variant burden analysis and functional classification
  - Heatmaps for AMR and virulence-associated genes

- Newcastle Disease Virus (NDV) Whole Genome Analysis
  - Mapping, depth and coverage statistics, SNP identification
  - Phylogenetic tree construction
  - Genome visualization and client-ready figures
  - Public data: PRJNA1395063 (SRR36622832, SRR36622833)

- Cytomegalovirus (CMV) Genome Analysis
  - QC, trimming, alignment, variant calling
  - Variant consequence annotation and per-gene mutation burden
  - Automated reporting using R

## Typical Workflow
- QC and trimming, reference preparation
- Alignment or assembly, variant calling
- Annotation, AMR and virulence screening
- Visualization, reporting, and summary tables

## Outputs
- Figures suitable for manuscripts and theses
- Reproducible pipelines and structured reports
- Metadata packages for public submissions when applicable
