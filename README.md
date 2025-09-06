# BODY PART SELECTIVITY Analyses – MATLAB Code

This repository contains MATLAB scripts used for the analyses reported in the manuscript  
**“Body-part selectivity in macaque Superior Temporal Sulcus: neural representations of heads, hands, rumps, genitalia, and beyond.”**


## Repository Structure
codesParts/
Exp1Codes/ # Scripts for Experiment 1 (face–body parts, representational analyses)
Exp2Codes/ # Scripts for Experiment 2 (clustering, MDS, anatomical mapping)
MSTCodes/ # Scripts for Experiment 3 (STS/MST analyses, d-primes, distance metrics)
README.md # This file


### **Exp1Codes/**
Representative analyses for the **body-part selectivity experiment**:
- `getClusterInMapsMergeConsStatsGrouped.m` – compute and visualize clusters on anatomical maps.
- `normRespStr.m` – normalize and structure responses for comparisons.
- `partsSilContChecker.m` – evaluate silhouette/contrast conditions.
- `plotFreqGrouped.m` – group-level frequency plots.

### **Exp2Codes/**
Scripts for the **clustering and MDS experiment**:
- `clustMapA_Raw.m` – clustering on raw correlation matrices.
- `mds.m` – non-metric multidimensional scaling (MDS).
- `plotDendrogramAll.m` – hierarchical clustering dendrograms.

### **MSTCodes/**
Scripts for the **STS/MST experiment**:
- `dprimes.m` – compute sensitivity indices (d′).
- `plotDistancePerPen.m` – plot representational distances per penetration.
- `plotPSTH.m` – peri-stimulus time histogram visualization.

---

## Data Organization

Analyses require data files provided separately via **OSF**.  
https://osf.io/cngz6/?view_only=b526742827a944109a950dc72fdced28











