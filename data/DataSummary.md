# Data Summary: Pathway Mining

This document catalogs dataset outputs for the MSigDB mining pipeline.

## Dataset Catalog

*   **`00_rawdata/pathway_genesets/datasets.xlsx`**:
    *   *Populated by:* `workflow/98_notebooks/00_DatabaseMining.qmd`
    *   *Structure:*
        *   **Sheet 1: "Pathways only"**: Contains the distinct list of discovered gene sets, their descriptions, and source database (GO, Reactome, WikiPathways, BioCarta, etc.).
        *   **Sheet 2: "Full Dataset"**: Maps every individual gene (symbol and Ensembl ID) to its matching pathway.

## Provenance and licence

`datasets.xlsx` is derived from the **Molecular Signatures Database (MSigDB)**, retrieved through the `msigdbr` R package:

*   **msigdbr version:** 25.1.1 (R 4.5.1). Mouse (*Mus musculus*, `db_species = 'MM'`) gene sets; the gene-set annotations come with the package and were not downloaded from the MSigDB website directly. The query date is the render date of `workflow/98_notebooks/00_DatabaseMining.html`.
*   **Citation:** Liberzon *et al.*, *Bioinformatics* 27:1739 (2011); Liberzon *et al.*, *Cell Systems* 1:417 (2015); Castanza *et al.*, *Nature Methods* 20:1619 (2023) (MSigDB v2023.1 and later). For `msigdbr`: Dolgalev I., *msigdbr: MSigDB Gene Sets for Multiple Organisms in a Tidy Data Format*, R package.
*   **Licence:** MSigDB is distributed by the Broad Institute and UCSD under a Creative Commons Attribution 4.0 licence. Some collections are derived from third-party sources (e.g. BioCarta, Reactome, WikiPathways, Gene Ontology), which may carry their own terms. Check the MSigDB licence page and the upstream sources before reusing or redistributing this file outside the project. The gene-set tables here are only a keyword-filtered subset.
