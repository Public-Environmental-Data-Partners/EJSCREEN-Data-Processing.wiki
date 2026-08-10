# Superfund Pipeline Quick Start Guide

This page provides a concise guide for executing the Superfund indicator pipeline locally. It is intended as a quick reference for users who want to run the pipeline without the development history, detailed validation results, troubleshooting notes, or additional implementation details.

> **Environment:** This workflow was developed and tested on macOS using Terminal (`zsh`) and Python 3.10. Commands are shown for this environment.

For detailed documentation, validation results, and development notes, see the [[Superfund Straw Pipeline Workflow]].

---

## 1. Start in the Scripts Directory

From the repository root:

```bash
cd scripts
```

---

## 2. Fetch Superfund Data

Download the EPA National Priorities List (NPL) boundary dataset:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 \
  fetch_raw.py --indicator superfund --mode local
```

The downloaded archive is stored under:

```text
superfund/pipeline/downloads/raw_npl_boundaries/
```

The expected input file is:

```text
NPL_Boundaries.zip
```

---

## 3. Preprocess Superfund Data

Extract and prepare the NPL boundary data:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 \
  superfund/superfund_preprocess.py local
```

The canonical geodatabase is written to:

```text
superfund/pipeline/preprocessed_input/npl_boundaries/NPL_Boundaries.gdb
```

---

## 4. Download Census Block-Group Boundaries

The indicator requires 2020 Census TIGER block-group boundaries for each jurisdiction being processed.

### Single-State Run

Example for Rhode Island:

```bash
python3 fetch_raw.py \
  --indicator shared \
  --download tiger_bg_2020 \
  --state RI \
  --mode local
```

### National Run

Download the required boundaries for all supported jurisdictions:

```bash
for STATE in AL AK AZ AR CA CO CT DE DC FL GA HI ID IL IN IA KS KY LA ME MD MA MI MN MS MO MT NE NV NH NJ NM NY NC ND OH OK OR PA RI SC SD TN TX UT VT VA WA WV WI WY PR; do
  python3 fetch_raw.py \
    --indicator shared \
    --download tiger_bg_2020 \
    --state "$STATE" \
    --mode local
done
```

Files that are already available locally are automatically skipped.

---

## 5. Generate Indicator Scores

### Single-State Run

Example for Rhode Island:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 \
  superfund/superfund_indicator.py local --state RI
```

The state output is written under:

```text
superfund/pipeline/output/indicators/RI/
```

The primary state output is:

```text
final_bg_scores.csv
```

Additional intermediate outputs may include:

```text
block_site_distances.csv
targeted_block_groups.csv
```

### National Run

Run the indicator sequentially for all supported jurisdictions:

```bash
for STATE in AL AK AZ AR CA CO CT DE DC FL GA HI ID IL IN IA KS KY LA ME MD MA MI MN MS MO MT NE NV NH NJ NM NY NC ND OH OK OR PA RI SC SD TN TX UT VT VA WA WV WI WY PR; do
  echo "Running $STATE"
  python3 superfund/superfund_indicator.py local --state "$STATE"
done
```

Outputs are written under:

```text
superfund/pipeline/output/indicators/
```

A complete national run produces outputs for 52 jurisdictions: all 50 states, the District of Columbia, and Puerto Rico.

---

## 6. Verify National Outputs

Confirm that a final score file was generated for every supported jurisdiction:

```bash
find superfund/pipeline/output/indicators \
  -name final_bg_scores.csv | wc -l
```

Expected result:

```text
52
```

List the jurisdiction output directories:

```bash
ls superfund/pipeline/output/indicators
```

---

## 7. Optional: Validate a State Output

To validate a reconstructed state indicator against the available reference data, first create the reference CSV.

Example for Rhode Island:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 \
  utilities/validation/ejam2csv.py \
  --state RI \
  --path utilities/validation/output \
  --data-type superfund
```

This creates:

```text
utilities/validation/output/RI/ejam_superfund_subset.csv
```

Then compare the reconstructed scores against the reference values:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 \
  utilities/validation/compareScores2Ejam.py \
  --state RI \
  --file-ejam utilities/validation/output/RI/ejam_superfund_subset.csv \
  --score-ejam proximity.npl \
  --file-b superfund/pipeline/output/indicators/RI/final_bg_scores.csv \
  --score-new superfund_score \
  --out utilities/validation/output/RI/RI_compare_ejam_superfund_subset_to_weighted_scores.png
```

Validation outputs are written under:

```text
utilities/validation/output/RI/
```

---

## Quick Verification

Preview a state output:

```bash
head superfund/pipeline/output/indicators/RI/final_bg_scores.csv
```

The final score file contains Census block-group GEOIDs and Superfund indicator scores.

Confirm the total number of national output files:

```bash
find superfund/pipeline/output/indicators \
  -name final_bg_scores.csv | wc -l
```

Expected result:

```text
52
```

---

## Final Output

Unlike O3 and PM2.5, this workflow produces separate final score files for each jurisdiction:

```text
superfund/pipeline/output/indicators/{STATE}/final_bg_scores.csv
```

For example:

```text
superfund/pipeline/output/indicators/RI/final_bg_scores.csv
```

A complete national execution produces one `final_bg_scores.csv` for each of the 52 supported jurisdictions.

---

## Detailed Documentation

For development history, troubleshooting, validation statistics, implementation details, and additional QA/QC information, see:

[[Superfund Straw Pipeline Workflow]]