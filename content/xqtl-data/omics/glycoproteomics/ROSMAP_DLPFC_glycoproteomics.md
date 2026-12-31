---
type: omics
modality: glycoproteomics
short_title: ROSMAP DLPFC
cohort: ROSMAP
context: DLPFC
access: controlled
status: staged
synapse_ids: [syn78855123, syn78854926, syn69670592, syn69670597, syn69670600, syn69670630, syn69865816]
lead_analysts: [FunGen-xQTL Analysis Working Group]
last_verified:
---

# ROSMAP DLPFC glycoproteomics

Religious Orders Study (ROS) or the Rush Memory and Aging Project (MAP) DLPFC glycoproteomics (N-glycosylation and glycation).

Please refer to [this document](../../study_info/ROSMAP.md) for an overview of the ROSMAP project.

## Contact

FunGen-xQTL Analysis Working Group

## Study Overview

- **PI**: David A. Bennett (Rush University Medical Center, Chicago, IL, USA)
- **Grant numbers**: U01AG046152, R01AG048015, U01AG061356, R01AG15819, U01AG061359
- **Publication**: PMID: 30084846
- **Genetics publication**: PMID: 40407102
- **Acknowledgement**: Study data were generated from postmortem brain tissue provided by the Religious Orders Study and Rush Memory and Aging Project (ROSMAP) cohort at Rush Alzheimer's Disease Center, Rush University Medical Center, Chicago.
- **Omics data**: [Glycoproteomics overview (syn78854926)](https://www.synapse.org/Synapse:syn78854926)
- **Genetics data**: [ng00067](https://dss.niagads.org/datasets/ng00067/)
- **Disease**: Alzheimer's Disease

## Dataset Details

### Overview

Glycoproteomics data profiling N-glycosylation and glycation of proteins from dorsolateral prefrontal cortex (DLPFC) tissue of ROSMAP participants. Protein glycosylation is quantified alongside standard protein abundance to characterize post-translational modifications relevant to Alzheimer's disease pathology.

- **Brain region**: Dorsolateral prefrontal cortex (DLPFC)
- **Data type**: Glycoproteomics (N-glycosylation mass spectrometry)
- **Platform**: Tandem mass tag (TMT) isobaric labeling mass spectrometry

### Molecular Phenotype Matrices

The [normalized glycopeptide abundance matrix (syn78855123)](https://www.synapse.org/Synapse:syn78855123) used in the glycoQTL analysis includes allele-summed TMEM106B abundances.

## QTL Analysis

QTL analysis for this dataset is documented in [../../qtl/glycoQTL/ROSMAP_DLPFC_glycoproteomics_qtl.md](../../qtl/glycoQTL/ROSMAP_DLPFC_glycoproteomics_qtl.md).

Flagship paper analyses:
- Fine-mapping (SuSiE): [syn69670592](https://www.synapse.org/Synapse:syn69670592)
- TWAS weight models: [syn77828034](https://www.synapse.org/Synapse:syn77828034) (the shared ROSMAP folder; all models are in [syn69670600](https://www.synapse.org/Synapse:syn69670600))
- Quantile TWAS (qTWAS) models: not available yet
- Multi-context colocalization (ColocBoost): [syn69670597](https://www.synapse.org/Synapse:syn69670597)
- AD GWAS–xQTL colocalization results: [syn69865816](https://www.synapse.org/Synapse:syn69865816)
- AD GWAS–xQTL colocalization models: [syn69670630](https://www.synapse.org/Synapse:syn69670630)
