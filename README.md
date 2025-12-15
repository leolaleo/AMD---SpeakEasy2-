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
