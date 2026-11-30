---
type: qtl
modality: eQTL
short_title: Knight ADRC brain
cohort: Knight-ADRC
context: parietal cortex
sample_size:
access: controlled
niagads: NG00184
status: staged
release:
synapse_ids: [syn69670592, syn69670600, syn69670597, syn69865816, syn69670630, syn70090816, syn70090844, syn74987548, syn74986587]
lead_analysts: [Chunming Liu]
last_verified:
methods:
  cis-QTL: done
  SuSiE: done
  TWAS: done
---

# Knight ADRC brain gene expression QTL

## Contact

Chunming Liu

## Links to QTL analysis notebooks

See notebooks in: 

- https://github.com/cumc/xqtl-analysis/tree/main/analysis/Wang_Columbia/KnightADRC/eQTL

The notebooks in this folder contain the commands and data wrangling codes for analysis of the expression data in KnightADRC. (data wrangling exist because not all data are processed using the xqtl-pipeline from the beginning and need to be reformatted to fit one intermediate step of the pipeline).

### Association data preprocessing

- [Knight_data_RNASeq.ipynb](https://github.com/cumc/xqtl-analysis/blob/main/analysis/Wang_Columbia/KnightADRC/eQTL/Knight_data_RNASeq.ipynb) shows the commands used for phenotype calling.

- [genotype_preprocessing.ipynb](https://github.com/cumc/xqtl-analysis/tree/main/analysis/Wang_Columbia/KnightADRC/eQTL/genotype_preprocessing.ipynb) shows the commands used for genotype processing and preparation steps.

- [phenotype_preprocessing.ipynb](https://github.com/cumc/xqtl-analysis/tree/main/analysis/Wang_Columbia/KnightADRC/eQTL/phenotype_preprocessing.ipynb) shows the commands used for the phenotype data processing and preparation steps.

- [covariate_preprocessing.ipynb](https://github.com/cumc/xqtl-analysis/tree/main/analysis/Wang_Columbia/KnightADRC/eQTL/covariates_preprocessing.ipynb) shows the commands used for the covariate data processing and preparation steps.

  
### Association scan using TensorQTL and summary statistics standardization

- [TensorQTL.ipynb](https://github.com/StatFunGen/xqtl-protocol/blob/main/code/SoS/association_scan/TensorQTL/TensorQTL.ipynb) provides the pipeline to generate TensorQTL cis association results for all QTLs. 
- [Knight_eQTL_commands](https://github.com/cumc/xqtl-analysis/blob/main/analysis/Wang_Columbia/cis_association/Knight_eQTL/command_generator.ipynb) provides information about the input files for TensorQTL cis association in the base_params variable in [generate_command_1].


### Path(s) to cis-QTL association testing

**output of TensorQTL.ipynb**


### Path(s) to fine-mapping with SuSiE RSS model

Fine-mapping model objects (SuSiE-RSS, `.rds`) for this dataset are in the [KNIGHT_eQTL folder (syn70090816)](https://www.synapse.org/Synapse:syn70090816), inside the [fine-mapping models folder (syn69670592)](https://www.synapse.org/Synapse:syn69670592) that holds every dataset's models.

### Path(s) to TWAS models

Pre-trained TWAS weight models for this dataset: [KNIGHT_eQTL folder (syn70090844)](https://www.synapse.org/Synapse:syn70090844), inside the [TWAS models folder (syn69670600)](https://www.synapse.org/Synapse:syn69670600)

Quantile TWAS (qTWAS) models: not available yet

### Path(s) to colocalization with SuSiE-coloc / ColocBoost

Multi-context colocalization models (ColocBoost): [KNIGHT folder (syn74987548)](https://www.synapse.org/Synapse:syn74987548), inside the [colocalization models folder (syn69670597)](https://www.synapse.org/Synapse:syn69670597)

AD GWAS–xQTL colocalization results: [syn69865816](https://www.synapse.org/Synapse:syn69865816)

AD GWAS–xQTL colocalization models: [KNIGHT folder (syn74986587)](https://www.synapse.org/Synapse:syn74986587), inside the [AD GWAS–xQTL colocalization models folder (syn69670630)](https://www.synapse.org/Synapse:syn69670630)