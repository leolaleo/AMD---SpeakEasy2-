# AMD---SpeakEasy2-
SpeakEasy2-based AMD gene co-expression network and hub stability analysis.


# Robust Community Detection and Hub Stability in AMD Gene Co-expression Networks

This repository contains the implementation for the project **"Robust Community Detection and Hub Stability in AMD Gene Co-expression Networks"**. The code builds gene–gene networks from retinal AMD transcriptomic data, applies the **SpeakEasy2** community detection algorithm, and evaluates:

- **Community structure** using adjusted mutual information (AMI) and Jensen–Shannon divergence (JSD)–based similarities
- **Seed stability** across 100 random SpeakEasy2 runs per partition
- **Hub stability** based on within-module degree (kWithin) and how often each gene is selected as a hub
- **Robustness to noise**, by augmenting the AMD panel with 100 additional transcriptome-wide genes

The analysis is performed separately for three partitions:
- `FULL`: all samples (MGS1 + MGS4)
- `MGS1`: early/control-like AMD
- `MGS4`: late AMD-like

The final pipeline focuses on **sparse AMI networks** (top 5% strongest similarities) and **SpeakEasy2** clustering to identify reproducible, biologically meaningful hub genes in complement and immune pathways.

## Methods Overview

1. **Input data**
   - Curated panel of 81 AMD-associated genes with log-transformed expression
   - Sample-level molecular grading system labels: MGS1 and MGS4
   - Optional noise-augmented panel with 100 additional genes (total 181 genes)

2. **Gene–gene similarity**
   - **AMI (Adjusted Mutual Information)** on robustly discretized expression ranks (decile binning)
   - **JSD (Jensen–Shannon divergence)** between normalized expression distributions, converted to similarity as `1 − JSD`

3. **Graph construction**
   - JSD experiments: full weighted graphs with all positive similarities (dense graphs; mainly used to show failure to form modules)
   - AMI experiments: **sparse weighted graphs** retaining only the top 5% strongest similarities (upper-triangular S_ij values), per partition

4. **Community detection (SpeakEasy2)**
   - Algorithm: **SpeakEasy2** (label-propagation–based community detection)
   - 100 random seeds per partition (`seed = 1…100`, `subcluster = 2`)
   - Per-seed metrics: weighted modularity, global transitivity, mean kWithin, edge density

5. **Stability analysis**
   - **Seed stability**: adjusted Rand index (ARI) and normalized mutual information (NMI) between seed 1 and each other seed
   - **Hub definition**: top 9% of genes per partition/run, ranked by within-module degree (kWithin) in the sparse AMI graph
   - **Hub stability**: number of seeds in which each gene appears in the top-9% hub set (`seeds_as_hub`, `hub_fraction`)

6. **Noise robustness**
   - Repeat the AMI + sparse + SpeakEasy2 pipeline after adding 100 "noise" genes from the full transcriptome
   - Compare global metrics and stable hubs between:
     - 81-gene AMD panel
     - 181-gene (AMD + noise) panel
