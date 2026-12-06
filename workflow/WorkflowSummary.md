# Workflow Summary: Pathway Database Mining

This document details the MSigDB query parameters, database filtering steps, and key parameters.

## Workflow & Parameters

*   **Notebook:** `workflow/98_notebooks/00_DatabaseMining.qmd`
*   **Input:** MSigDB gene sets bundled with the `msigdbr` R package (v25.1.1); no live API call.
*   **Output:** `data/00_rawdata/pathway_genesets/datasets.xlsx`
*   **Search Parameters:**
    *   *Species:* *Mus musculus* (MM)
    *   *Keyword Regex Pattern:* Matching `\biron\b`, `\bferroptosis\b`, `\bglutathione\b`, `\bheme\b`, `\breactive oxygen species\b`, `\bROS\b`, `\boxidative stress\b`, `\bantioxidant\b`, `\blipid peroxidation\b`, `\bphospholipid peroxidation\b`, `\blipid hydroperoxide\b`, and `\blipid oxidation\b`.
*   **Decisions & Logic:**
    *   *Exclusions:* Excluded MSigDB collection `M1` because it solely maps positional cytogenetic bands rather than biological pathways.
    *   *Regex Boundaries:* Used word boundaries (`\b`) to prevent false-positive matches of unrelated genes (e.g. matching "iron" but avoiding "environment").
    *   *Ensembl Validation:* Dropped genes lacking a valid ENSEMBL identifier to keep the datasets compatible with downstream pipelines.
