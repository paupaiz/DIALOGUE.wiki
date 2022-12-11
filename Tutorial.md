As input DIALOGUE gets single-cell profiles of different cell types (see `tpm`, below). For simplicity, we describe the pipeline when applied to single-cell transcriptomes, but it can be applied to map other cellular modalities (e.g., scATAC-seq, CITE-Seq, etc.). 

It is usually recommended to also provide a more compact representation of the gene expression (`X` below); for example, the first Principle Components (PCs) based on the PCA of each cell type.

The input is provided as `cell.type` objects, each representing a specific cell type or subtype. You can generate these `cell.type` objects with

```R
make.cell.type(name = "Cell.type.name",tpm,samples,X,metadata)
```

where `name` is the cell type name (e.g., "macrophage", "DC", etc.);

`tpm` (m x n) is the single-cell gene expression matrix;

`samples` (n x 1) is the sample identity of each cell; if the data has spatial coordinates then each niche within the tissue is considered to be a different "sample", giving more statistical power to identify multicellular programs (MCPs);

`X` (n x k<sub>1</sub>) the "original feature space"; these can be PCs, NMF components, the gene expression matrix, or any other representation. It is recommended to use a representation with `k1 << n`, and perform the initial dimensionality reduction when using only cells of a specific type or subtype to adequately capture the variation within that specific subset.

`metadata` (n x k<sub>2</sub>) includes any other features of the cells that you might want to include as potential confounders or as biologically meaningful properties. DIALOGUE can then control for the former (see `conf` below) and examine the association of the resulting MCPs with the latter. DIALOGUE always controls for technical variability using the scaled log-transformed number of reads and/or genes detected, which you can also provide as a `cellQ` column on the `metadata`.

See `?DIALOGUE::make.cell.type` for more information.

To run DIALOGUE, generate `rA` a list of the `cell.type` objects you want to include in the analysis ([see example](https://github.com/livnatje/DIALOGUE/wiki/Example)), decide how many MCPs you want to identify (`k`), and call:

```R
R<-DIALOGUE.run(rA = rA, # list of cell.type objects
                main = "My.data",
                k = 3, # number of MCPs to identify
                results.dir = "DIALOGUE.results/", 
                conf = c("gender","sample.quality","cellQ"), # any potential confounders DIALOGUE needs to account for; default is "cellQ" 
                pheno = "pathology") # if there is a specific phenotype of interest, specify it here, and DIALOGUE will test its association with the resulting MCPs
```

Note that DIALOGUE will always find the same MCPs or a subset of them, no matter which `k` is used.

If there are any potential confounders DIALOGUE needs to account for, specify them with `conf`. By default, it will just use the "cellQ" column.

See ```?DIALOGUE::DIALOGUE.run``` for more information.

## Output

DIALOGUE will identify sets of co-regulated genes across the different cell types, which we call multicellular programs (MCPs). Each MCP consists of several cell-type-specific gene subsets.

The output `R` includes:

`MCPs` - the MCPs given as a list of gene sets;

`scores` - the MCPs' scores in each cell;

`gene.pval` - the cross-cell-type p-values of each gene in the MCP;

`pref` - the correlation (R) and association (mixed-effects p-value) between the cell-type-specific components of each MCP.

`pheno` -  the association of each MCP with the phenotype of interest, given as direction times -log<sub>10</sub>(p-value).

DIALOGUE will also generate different plots as explained [here](https://github.com/livnatje/DIALOGUE/wiki/Visualization).

