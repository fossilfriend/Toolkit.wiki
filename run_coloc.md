### Introduction

script: [run_coloc](https://github.com/fossilfriend/Toolkit/blob/master/Colocalization/bin/run_coloc)

**NOTE: script was written initially for a specific analysis / needs to be modified for general application; details will be provided below as they are discovered.**

> wrapper, executable Rscript that takes a config file that defines the input, executes coloc, processes the result and generates human readable output/graphics

> uses [Toolkit/lib/R/colocalization.R](https://github.com/fossilfriend/Toolkit/blob/master/Colocalization/Colocalization/lib/R/colocalization.R) to do the actual work

> depends on install of coloc directly from https://github.com/chr1swallace/coloc, not from Bioconductor

### Config File

* [sample config file](https://github.com/fossilfriend/Toolkit/blob/master/Colocalization/sample-config/run_coloc_config.json)

### Input File formats

#### GWAS
  * assumes tab-delimited, but can specify alternative delimiter for the condition in config file using `sep` attribute
  * expected fields: 
     * `chr`: required
     * `position`: required
     * `marker`: required / unique label for each variant / used to exact match between files (e.g., chr10:365626:A:C or rsId)
     * one of `pvalue` or `neg_log10_pvalue`: required / if `neg_log10_pvalue` must specify `transform_pvalue` for condition in config file
     * `frequency`: required
     * `beta`: required
     * `variance`: required

#### spans / regions
  * tab-delimited
  * expected fields (all required): `label`, `chr`, `start`, `end`
  * **comment out lines [#35-37](https://github.com/fossilfriend/Toolkit/blob/b617271ebe9995f95105d3ad15e63c0e5cdabc7a/Colocalization/bin/run_coloc#L35) as only relevant to specific analysis**

