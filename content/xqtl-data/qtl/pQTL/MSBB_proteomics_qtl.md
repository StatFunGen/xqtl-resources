---
type: qtl
modality: pQTL
short_title: MSBB brain
cohort: MSBB
context: brain
sample_size:
access: controlled
niagads: NG00184
status: staged
release:
synapse_ids: [syn69670592, syn69670600, syn69670597, syn69865816, syn69670630, syn70090821, syn70090848, syn74987534, syn74986553]
lead_analysts: [Minghui Wang]
last_verified:
methods:
  cis-QTL: done
  SuSiE: done
  TWAS: done
---

# MSBB brain proteomics QTL
## Contact

Minghui Wang

## Links to QTL analysis notebooks

See notebooks in: 

- https://github.com/cumc/xqtl-analysis/tree/main/analysis/Wang_Columbia/MSBB/pQTL

The notebooks in this folder contain the commands and data wrangling codes for analysis of the expression data in MSBB. (data wrangling exist because not all data are processed using the xqtl-pipeline from the beginning and need to be reformatted to fit one intermediate step of the pipeline).

### Association data preprocessing

- [genotype_preprocessing.ipynb](https://github.com/cumc/xqtl-analysis/tree/main/analysis/TCW_BU/MSBB/genotype_preprocessing) shows the commands used for genotype processing and preparation steps.
- [phenotype_preprocessing.ipynb](https://github.com/cumc/xqtl-analysis/blob/main/analysis/TCW_BU/MSBB/pqtl/01-phenotype_preprocessing.R) shows the commands used for the phenotype data processing and preparation steps.
- [covariate_preprocessing.ipynb](https://github.com/cumc/xqtl-analysis/blob/main/analysis/TCW_BU/MSBB/mqtl/03-Covariates_Preprocessing.ipynb) shows the commands used for the covariate data processing and preparation steps.
  Genotype data and covariate data are the same for MSBB.
  
### Association scan using TensorQTL and summary statistics standardization

- [TensorQTL.ipynb](https://github.com/StatFunGen/xqtl-protocol/blob/main/code/SoS/association_scan/TensorQTL/TensorQTL.ipynb) provides the pipeline to generate TensorQTL cis association results for all QTLs. 
- [MSBB_pQTL](https://github.com/cumc/xqtl-analysis/blob/main/analysis/Wang_Columbia/cis_association/MSBB_pQTL/command_generator.ipynb) provides information about the input files for TensorQTL cis association in the base_params variable in [generate_command_1].


### Path(s) to cis-QTL association testing

**output of TensorQTL.ipynb**


### Path(s) to fine-mapping with SuSiE RSS model

Fine-mapping model objects (SuSiE-RSS, `.rds`) for this dataset are in the [MSBB_pQTL folder (syn70090821)](https://www.synapse.org/Synapse:syn70090821), inside the [fine-mapping models folder (syn69670592)](https://www.synapse.org/Synapse:syn69670592) that holds every dataset's models.

### Path(s) to TWAS models

Pre-trained TWAS weight models for this dataset: [MSBB_pQTL folder (syn70090848)](https://www.synapse.org/Synapse:syn70090848), inside the [TWAS models folder (syn69670600)](https://www.synapse.org/Synapse:syn69670600)

Quantile TWAS (qTWAS) models: not available yet

### Path(s) to colocalization with SuSiE-coloc / ColocBoost

Multi-context colocalization models (ColocBoost): [MSBB folder (syn74987534)](https://www.synapse.org/Synapse:syn74987534), inside the [colocalization models folder (syn69670597)](https://www.synapse.org/Synapse:syn69670597)

AD GWAS–xQTL colocalization results: [syn69865816](https://www.synapse.org/Synapse:syn69865816)

AD GWAS–xQTL colocalization models: [MSBB folder (syn74986553)](https://www.synapse.org/Synapse:syn74986553), inside the [AD GWAS–xQTL colocalization models folder (syn69670630)](https://www.synapse.org/Synapse:syn69670630)
