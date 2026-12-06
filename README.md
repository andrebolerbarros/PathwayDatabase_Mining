# Pathway Database Mining for Gene Sets of Interest

Query MSigDB using the `msigdbr` package to identify pathways associated with 'Ferroptosis', 'Iron', and 'Lipid Oxidation' in *Mus musculus*.

## Directory Structure

```
PathwayDatabase_Mining/
├── data/                         # Project datasets
│   └── 00_rawdata/               # Contains Excel outputs of the query
│       └── pathway_genesets/
│           └── datasets.xlsx     # Output pathway spreadsheet
├── results/                      # Downstream enrichment results (future)
└── workflow/                     # Notebooks & scripts
    └── 98_notebooks/             # Quarto database query pipelines (.qmd + rendered .html)
```

## Notebooks & Scripts Catalog

*   **`workflow/98_notebooks/00_DatabaseMining.qmd`**: Queries all active MSigDB subcollections for keywords, filters by *Mus musculus*, and exports full and filtered pathway sheets.

## Requirements

R >= 4.5 with `tidyverse`, `msigdbr` and `writexl` (and `pacman`, which the notebook uses to load them). The rendered notebook was produced with R 4.5.1, msigdbr 25.1.1, tidyverse 2.0.0 and writexl 1.5.4. The query reads gene sets bundled with `msigdbr`, so no internet connection is needed once the package is installed. Render from `workflow/98_notebooks/`; the spreadsheet is written to `data/00_rawdata/pathway_genesets/`.

## Data source

`data/00_rawdata/pathway_genesets/datasets.xlsx` is a keyword-filtered subset of MSigDB (mouse collections) obtained through `msigdbr`. MSigDB is distributed under CC BY 4.0, but some collections derive from third-party sources with their own terms. See [Data Summary](./data/DataSummary.md) for citations and licence notes before reusing the file.

## Repo Summaries

Detailed descriptions of data files, parameters, and workflow details are located in:
*   [Workflow Summary](./workflow/WorkflowSummary.md)
*   [Data Summary](./data/DataSummary.md)
*   [Results Summary](./results/ResultsSummary.md)

## License

MIT — see [`LICENSE`](./LICENSE).
