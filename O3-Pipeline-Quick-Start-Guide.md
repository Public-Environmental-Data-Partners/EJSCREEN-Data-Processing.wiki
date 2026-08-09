# Ozone (O3) Pipeline Quick Start Guide

This page provides a concise guide for executing the Ozone (O3) indicator pipeline locally. It is intended as a quick reference for users who want to run the pipeline without the development history and troubleshooting details.

> **Environment:** This workflow was developed and tested on macOS using Terminal (`zsh`) and `python3`. Commands are shown for this environment.

For implementation notes, troubleshooting, validation results, and development history, see the [[O3 Straw Pipeline Local Workflow]].

---

## 1. Start in the Scripts Directory

From the repository root:

```bash
cd scripts
```

---

## 2. Fetch Ozone Data

```bash
python3 fetch_raw.py --indicator o3 --mode local
```

This downloads the 2020 ozone data required by the pipeline.

---

## 3. Fetch Census Block Group Data

For a state-level run, download the required shared TIGER block-group data.

Example for Rhode Island:

```bash
python3 fetch_raw.py --indicator shared --download tiger_bg_2020 --state RI --mode local
```

The pipeline also requires the corresponding Census block-weight file under:

```text
shared/pipeline/preprocessed_input/census_block_weights_2020/
```

For example:

```text
census_block_weights_2020_RI.csv
```

For a national run, the block-weight files for all available states must be present in this directory.

---

## 4. Preprocess Ozone Data

```bash
python3 o3/o3_preprocess.py local
```

This prepares the raw ozone data for indicator generation.

---

## 5. Generate Indicator Scores

### Single-State Run

Example for Rhode Island:

```bash
python3 o3/o3_indicator.py local --state RI
```

The state output is written under:

```text
o3/pipeline/output/indicators/RI/
```

The main state output is:

```text
final_bg_scores.csv
```

### National Run

Once all required state Census block-weight files are available, run:

```bash
python3 o3/o3_indicator.py local
```

This processes all available states and writes individual state outputs under:

```text
o3/pipeline/output/indicators/
```

---

## 6. Concatenate State Outputs

Combine the state-level indicator scores into one national CSV:

```bash
python3 shared/indicator_concat.py o3/pipeline/output/indicators o3_score
```

Final combined output:

```text
o3/pipeline/output/indicators/combined_o3_score.csv
```

---

## 7. Optional: Validate a State Output

To validate a reconstructed state indicator against the available reference data, first create the reference CSV.

Example for Rhode Island:

```bash
python3 utilities/validation/ejam2csv.py --state RI --path output --data-type o3
```

Then run:

```bash
bash o3/run_state_validation.sh RI local output/RI/ejam_o3_subset.csv
```

Validation outputs are written under:

```text
utilities/validation/output/RI/
```

---

## Quick Verification

Confirm that the national output exists:

```bash
ls -lh o3/pipeline/output/indicators/combined_o3_score.csv
```

Preview the output:

```bash
head o3/pipeline/output/indicators/combined_o3_score.csv
```

Check the number of rows:

```bash
wc -l o3/pipeline/output/indicators/combined_o3_score.csv
```

---

## Final Output

The primary output of the O3 pipeline is:

```text
o3/pipeline/output/indicators/combined_o3_score.csv
```

This file contains the combined Census block-group ozone indicator scores for all processed states.

---

## Detailed Documentation

For development history, troubleshooting, dependency installation, validation results, and additional implementation details, see:

[[O3 Straw Pipeline Local Workflow]]