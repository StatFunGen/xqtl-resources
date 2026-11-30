---
type: omics
modality: expression
short_title: MetaBrain
cohort: MetaBrain
context: 5 brain regions
status: staged
synapse_ids: [syn69670592, syn69670597, syn69670600, syn69670630, syn69865816]
lead_analysts: []
last_verified:
---

# MetaBrain brain gene expression

## Summary

MetaBrain is a large-scale meta-analysis of brain expression data across multiple brain regions and cohorts. The resource aggregates RNA-seq data from multiple independent studies to enable robust eQTL discovery across brain regions relevant to neurological and psychiatric disorders.

## Dataset Information

- **Cohorts**: Multiple cohorts (see [MetaBrain.nl](https://www.metabrain.nl/))
- **Brain regions**: Cerebellum, Cortex, Basal ganglia, Spinal cord, Hippocampus
- **Data type**: Bulk RNA-seq
- **Samples**: differ by region; see de Klein et al. 2023, *Nature Genetics* 55, 377–388

## Omics Data

### Gene expression matrices

Expression matrices (TMM-normalized counts) available from [MetaBrain.nl](https://www.metabrain.nl/).

## QTL Analysis
QTL analysis for this dataset is documented in [../../qtl/eQTL/MetaBrain_brain_expression_qtl.md](../../qtl/eQTL/MetaBrain_brain_expression_qtl.md).

Flagship paper analyses:
- Fine-mapping (SuSiE-rRSS): [syn69670592](https://www.synapse.org/Synapse:syn69670592)
- TWAS weight models: not currently available on the AD Knowledge Portal for this dataset
- Quantile TWAS (qTWAS) models: not available yet
- Multi-context colocalization (ColocBoost): [syn69670597](https://www.synapse.org/Synapse:syn69670597)
- AD GWAS–xQTL colocalization results: [syn69865816](https://www.synapse.org/Synapse:syn69865816)
- AD GWAS–xQTL colocalization models: [syn69670630](https://www.synapse.org/Synapse:syn69670630)
