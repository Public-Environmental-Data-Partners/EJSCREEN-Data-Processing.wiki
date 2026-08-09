# PM2.5 Pipeline Quick Start Guide

This page provides a concise guide for executing the PM2.5 indicator pipeline locally. It is intended as a quick reference for users who want to run the pipeline without the development history, detailed validation results, or additional implementation notes.

> **Environment:** This workflow was developed and tested on macOS using Terminal (`zsh`) and `python3`. Commands are shown for this environment.

For detailed documentation and validation results, see the [[PM2.5 Straw Pipeline Local Workflow]].

---

## 1. Start in the Scripts Directory

From the repository root:

```bash
cd scripts
```

---

## 2. Fetch PM2.5 Data

```bash
python3 fetch_raw.py --indicator pm25 --mode local
```

This downloads the national 2020 PM2.5 dataset required by the pipeline.

The raw data are stored under:

```text
pm25/pipeline/downloads/2020/
```

---

## 3. Preprocess PM2.5 Data

```bash
python3 pm25/pm25_preprocess.py local
```

This prepares the raw PM2.5 data for indicator generation.

---

## 4. Generate Indicator Scores

The pipeline requires Census block-weight files under:

```text
shared/pipeline/preprocessed_input/census_block_weights_2020/
```

For example:

```text
census_block_weights_2020_RI.csv
```

For a national run, the block-weight files for all available states must be present in this directory.

### Single-State Run

Example for Rhode Island:

```bash
python3 pm25/pm25_indicator.py local --state RI
```

The state output is written under:

```text
pm25/pipeline/output/indicators/RI/
```

The main state output is:

```text
final_bg_scores.csv
```

### National Run

Run the indicator without specifying a state:

```bash
python3 pm25/pm25_indicator.py local
```

This processes all available states and writes individual state outputs under:

```text
pm25/pipeline/output/indicators/
```

---

## 5. Concatenate State Outputs

Combine the state-level PM2.5 scores into one national CSV:

```bash
python3 shared/indicator_concat.py pm25/pipeline/output/indicators pm25_score
```

Final combined output:

```text
pm25/pipeline/output/indicators/combined_pm25_score.csv
```

---

## 6. Optional: Validate a State Output

To validate a reconstructed state indicator against the available reference data, first create the reference CSV.

Example for Rhode Island:

```bash
python3 utilities/validation/ejam2csv.py --state RI --path output --data-type pm25
```

This creates:

```text
output/RI/ejam_pm25_subset.csv
```

Then run:

```bash
bash pm25/run_state_validation.sh RI local output/RI/ejam_pm25_subset.csv
```

Validation outputs are written under:

```text
utilities/validation/output/RI/
```

---

## Quick Verification

Confirm that the national output exists:

```bash
ls -lh pm25/pipeline/output/indicators/combined_pm25_score.csv
```

Preview the output:

```bash
head pm25/pipeline/output/indicators/combined_pm25_score.csv
```

Check the number of rows:

```bash
wc -l pm25/pipeline/output/indicators/combined_pm25_score.csv
```

A complete national run produced 238,193 Census block-group records.

---

## Final Output

The primary output of the PM2.5 pipeline is:

```text
pm25/pipeline/output/indicators/combined_pm25_score.csv
```

The file contains Census block-group GEOIDs and PM2.5 indicator scores for all processed states.

---

## Detailed Documentation

For additional implementation details, validation results, and development documentation, see:

[[PM2.5 Straw Pipeline Local Workflow]]