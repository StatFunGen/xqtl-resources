---
type: qtl
modality: eQTL
short_title: MSBB brain
cohort: MSBB
context: 4 brain regions
sample_size:
access: controlled
niagads: NG00184
status: staged
release:
synapse_ids: [syn69670592, syn69670600, syn69670597, syn69865816, syn69670630, syn70095508, syn70094766, syn74987534, syn74986553]
lead_analysts: [Minghui Wang]
last_verified:
methods:
  cis-QTL: done
  SuSiE: done
  TWAS: done
---

# MSBB brain gene expression QTL

## Contact

Minghui Wang

## Links to QTL analysis notebooks

See notebooks in: 

- https://github.com/cumc/xqtl-analysis/tree/main/analysis/Wang_Columbia/MSBB/eQTL

The notebooks in this folder contain the commands and data wrangling codes for analysis of the expression data in MSBB. (data wrangling exist because not all data are processed using the xqtl-pipeline from the beginning and need to be reformatted to fit one intermediate step of the pipeline).

### Association data preprocessing
#### Genotype data preprocessing

#### Principal component analysis for eQTL mapping

#### Phenotype data preprocessing

#### Covariate data preprocessing

### Association scan using TensorQTL and summary statistics standardization


- [TensorQTL.ipynb](https://github.com/StatFunGen/xqtl-protocol/blob/main/code/SoS/association_scan/TensorQTL/TensorQTL.ipynb) provides the pipeline to generate TensorQTL cis association results for all QTLs. 
- [MSBB_eQTL](https://github.com/cumc/xqtl-analysis/blob/main/analysis/Wang_Columbia/cis_association/MSBB_eQTL/command_generator.ipynb) provides information about the input files for TensorQTL cis association in the base_params variable in [generate_command_1].

### Path(s) to cis-QTL association testing

**output of TensorQTL.ipynb**


### Path(s) to fine-mapping with SuSiE RSS model

Fine-mapping model objects (SuSiE-RSS, `.rds`) for this dataset are in the [MSBB_eQTL folder (syn70095508)](https://www.synapse.org/Synapse:syn70095508), inside the [fine-mapping models folder (syn69670592)](https://www.synapse.org/Synapse:syn69670592) that holds every dataset's models.

### Path(s) to TWAS models

Pre-trained TWAS weight models for this dataset: [MSBB_eQTL folder (syn70094766)](https://www.synapse.org/Synapse:syn70094766), inside the [TWAS models folder (syn69670600)](https://www.synapse.org/Synapse:syn69670600)

Quantile TWAS (qTWAS) models: not available yet

### Path(s) to colocalization with SuSiE-coloc / ColocBoost

Multi-context colocalization models (ColocBoost): [MSBB folder (syn74987534)](https://www.synapse.org/Synapse:syn74987534), inside the [colocalization models folder (syn69670597)](https://www.synapse.org/Synapse:syn69670597)

AD GWAS–xQTL colocalization results: [syn69865816](https://www.synapse.org/Synapse:syn69865816)

AD GWAS–xQTL colocalization models: [MSBB folder (syn74986553)](https://www.synapse.org/Synapse:syn74986553), inside the [AD GWAS–xQTL colocalization models folder (syn69670630)](https://www.synapse.org/Synapse:syn69670630)
