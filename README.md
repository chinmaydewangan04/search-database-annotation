# Database Search and Annotation (Task 02)

## Overview
This project documents an NCBI Nucleotide BLAST (`blastn`) search using the human tumor protein p53 (*TP53*) non-coding transcript variant 14 (`NR_176326.1`, 2,399 bp) as the query sequence against the standard nucleotide database. The search returned **100 unique subject sequences** across **9,120 high-scoring segment pairs (HSPs)**.

## Search Parameters
Recorded directly from the NCBI BLAST Search Summary (RID: `J6HZXXK7016`):

| Parameter | Value |
| :--- | :--- |
| **Program** | `blastn` (megablast) |
| **Word size** | `28` |
| **Expect value (E-value) threshold** | `0.05` |
| **Hitlist size** | `100` |
| **Match / Mismatch scores** | `1, -2` |
| **Gap costs** | `0, 2.5` (Linear) |
| **Low Complexity Filter** | Yes (`L;m;`) |
| **Genetic Code** | `1` (Standard) |
| **Database Posted Date** | Dec 12, 2026 |
| **Database Size** | 133,840,724 sequences (1,113,745,853,336 letters) |
| **Effective Query Length** | 2,361 bp |
| **Effective Search Space** | 2,617,546,037,650,464 |

## Annotation Table (Top 10 Unique Matches)
The table below summarizes the best-scoring alignment (HSP) for each of the top 10 unique subject accessions extracted from `output/blast_hit_table.csv`:

| Accession | Description / Transcript Relationship | Identity (%) | Alignment Length (bp) | Mismatches | Gap Opens | E-value | Bit Score |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `NR_176326.1` | Self-hit: *Homo sapiens TP53* transcript variant 14 (non-coding RNA) | 100.00% | 2,399 | 0 | 0 | 0.0 | 4,431 |
| `NM_001407265.1` | *Homo sapiens TP53* mRNA isoform | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |
| `NM_001407266.1` | *Homo sapiens TP53* mRNA isoform | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |
| `NM_001126118.2` | *Homo sapiens TP53* mRNA isoform | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |
| `NM_001276697.3` | *Homo sapiens TP53* mRNA isoform | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |
| `NM_001276761.3` | *Homo sapiens TP53* mRNA isoform | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |
| `NM_000546.6` | *Homo sapiens TP53* canonical mRNA (transcript variant 1) | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |
| `HG975427.1` | *Homo sapiens TP53* transcript / cDNA sequence | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |
| `NM_001407262.1` | *Homo sapiens TP53* mRNA isoform | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |
| `JN900492.1` | *Homo sapiens TP53* transcript / cDNA sequence | 100.00% | 1,699 | 0 | 0 | 0.0 | 3,138 |

## Biological Interpretation
1. **Exact Self-Match Confirmation:** The top hit (`NR_176326.1`) aligns across the entire 2,399 bp query with **100.00% identity**, zero mismatches, zero gaps, a bit score of **4,431**, and an E-value of **0.0**, confirming sequence integrity and exact database indexing.
2. **Conserved 3' Region Across *TP53* Isoforms:** The next nine top matches all share an identical **1,699 bp** block spanning query positions **701–2,399** at **100.00% identity** (bit score **3,138**, E-value **0.0**), including the canonical protein-coding transcript `NM_000546.6`. Biologically, this reflects alternative splicing at the 5' end of *TP53*: while different isoforms vary in their 5' exons (explaining the split alignment at positions 1–707 with 99.4–99.9% identity and small indels), they share a completely conserved 3' coding and untranslated region (UTR).
3. **Overall Hit Distribution & Conservation:** Across all **100 unique subject sequences** in the hit table, percent identity for the best HSP per subject ranges from **89.11%** to **100.00%** (mean **96.72%**, median **97.03%**, standard deviation **3.19%**). High identity and E-values of 0.0 across the top hits indicate strong evolutionary conservation of the *TP53* locus, consistent with its essential role as a tumor suppressor gene ("guardian of the genome").

## Repository Structure
- `data/query_sequence.fasta`: Input query sequence (`NR_176326.1`).
- `output/blast_hit_table.csv`: Raw BLAST hit table exported from NCBI.
- `README.md`: Search parameters, annotation table, and biological interpretation.