---
type: qtl
modality: eQTL
short_title: MetaBrain
cohort: MetaBrain
context: 5 brain regions
access:
status: staged
release:
synapse_ids: [syn69670592, syn69670600, syn69670597, syn69865816, syn69670630, syn70090820]
lead_analysts: [FunGen-xQTL Analysis Team]
last_verified:
methods:
  cis-QTL: done
  SuSiE: done
---

# MetaBrain brain gene expression QTL

MetaBrain multi-region bulk RNA-seq gene expression data used for validation of eQTL signals in the FunGen-xQTL flagship study.

## Contact

FunGen-xQTL Analysis Team

## Study Overview

- Study name: MetaBrain brain expression eQTL
- Study Description: Large-scale brain eQTL meta-analysis across five brain regions used as a validation and replication resource. All five MetaBrain contexts were used to replicate xQTL signals identified in the ROSMAP, MSBB, and MiGA cohorts.
- Brain regions: Cerebellum, Cortex, Basal ganglia, Spinal cord, Hippocampus
- Reference: de Klein et al. 2023, *Nature Genetics* 55, 377–388

## Analysis Details

MetaBrain summary statistics were obtained from the [MetaBrain resource](https://www.metabrain.nl/) and used as an independent eQTL replication dataset in the FunGen-xQTL flagship analysis. Fine-mapping and colocalization were performed in parallel with the primary FunGen-xQTL datasets.

## Links to QTL analysis notebooks

See MetaBrain processing notebooks in:
- https://github.com/cumc/fungen-xqtl-analysis/tree/main/analysis/MetaBrain

### Path(s) to summary statistics

- MetaBrain portal: https://www.metabrain.nl/

### Path(s) to fine-mapping with SuSiE-rRSS model

Fine-mapping model objects (SuSiE-rRSS, `.rds`) for this dataset are in the [MetaBrain folder (syn70090820)](https://www.synapse.org/Synapse:syn70090820), inside the [fine-mapping models folder (syn69670592)](https://www.synapse.org/Synapse:syn69670592) that holds every dataset's models.

### Path(s) to TWAS models

Pre-trained TWAS weight models for this context: [syn69670600](https://www.synapse.org/Synapse:syn69670600)

Quantile TWAS (qTWAS) models: not available yet

### Path(s) to colocalization with SuSiE-coloc / ColocBoost

Multi-context colocalization models (ColocBoost): [syn69670597](https://www.synapse.org/Synapse:syn69670597)

AD GWAS–xQTL colocalization results: [syn69865816](https://www.synapse.org/Synapse:syn69865816)

AD GWAS–xQTL colocalization models: [syn69670630](https://www.synapse.org/Synapse:syn69670630)
