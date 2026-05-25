# Ozone ('o3') Straw Pipeline Local Workflow

This page documents the local workflow used to run the Ozone ('o3') indicator pipeline for Rhode Island ('RI') on macOS. The workflow was later extended to run the full O3 pipeline nationally for all available states.

## System Information

- OS: macOS
- Terminal: macOS Terminal using 'zsh'
- Python command used: 'python3'
- Git branch: 'indicators'

## Starting Directory

From the repository root, move into the 'scripts' directory:

```bash
cd scripts
```

## Step 1: Fetch O3 Raw Data

```bash
python3 fetch_raw.py --indicator o3 --mode local
```

Expected result: downloads the 2020 ozone daily 8-hour maximum file.

## Step 2: Fetch Shared TIGER Block Group Data

```bash
python3 fetch_raw.py --indicator shared --download tiger_bg_2020 --state RI --mode local
```

Issue encountered:

```text
No module named 'pyproj'
```

Fix:

```bash
python3 -m pip install pyproj
```

Then rerun the fetch command.

## Step 3: Preprocess O3 Data

```bash
python3 o3/o3_preprocess.py local
```

Expected output includes annual average concentration minimum and maximum values.

## Step 4: Generate O3 Indicator Scores

```bash
python3 o3/o3_indicator.py local --state RI
```

Issue encountered: missing local census block weights file.

This was resolved after the required shared/preprocessed input became available locally.

Expected success message:

```text
Completed Ozone block-group indicator generation for 1 state: RI
```

## Step 5: Convert EJAM Output to CSV

```bash
python3 utilities/validation/ejam2csv.py --state RI --path output --data-type o3
```

Issue encountered:

```text
No module named 'dotenv'
```

Fix:

```bash
python3 -m pip install python-dotenv
```

Expected output:

```text
Wrote 792 rows × 10 columns to output/RI/ejam_o3_subset.csv
```

## Step 6: Run State Validation

```bash
bash o3/run_state_validation.sh RI local output/RI/ejam_o3_subset.csv
```

Issue encountered:

```text
No module named 'geopandas'
```

Fix:

```bash
python3 -m pip install geopandas
```

Another issue encountered was an incorrect duplicated `shared/shared` path. This was resolved by pulling the newest `indicators` branch:

```bash
cd ..
git pull origin indicators
cd scripts
```

Then rerun:

```bash
bash o3/run_state_validation.sh RI local output/RI/ejam_o3_subset.csv
```

Expected validation outputs include:

```text
Matched ids (inner join): 792
Mean absolute difference: 6.34395e-05
RMSE: 9.11358e-05
Pearson r: 1
```

Validation output files:

```text
utilities/validation/output/RI/matched_rows_o3.csv
utilities/validation/output/RI/RI_compare_ejam_o3_subset_to_final_bg_scores.png
utilities/validation/output/RI/RI_map_o3_ejam_new_diff.png
```

## Step 7: Concatenate Indicator Output

```bash
python3 shared/indicator_concat.py o3/pipeline/output/indicators o3_score
```

Expected final output:

```text
scripts/o3/pipeline/output/indicators/combined_o3_score.csv
```

For the RI test run, this produced 792 rows.

## Step 8: Run O3 Pipeline for All States

To run the O3 indicator nationally, all state block-weight CSVs were downloaded from the AWS bucket and placed in:

```text
shared/pipeline/preprocessed_input/census_block_weights_2020/
```

Example filenames:

```text
census_block_weights_2020_AL.csv
census_block_weights_2020_AK.csv
census_block_weights_2020_RI.csv
```

Run the O3 indicator without specifying a state:

```bash
python3 o3/o3_indicator.py local
```

Expected result:

```text
Completed Ozone block-group indicator generation for 49 states
```

Per-state outputs are written to:

```text
o3/pipeline/output/indicators/
```

Each state directory contains:

```text
final_bg_scores.csv
```

## Step 9: Concatenate National Outputs

```bash
python3 shared/indicator_concat.py o3/pipeline/output/indicators o3_score
```

Expected output:

```text
o3/pipeline/output/indicators/combined_o3_score.csv
```

The combined national output contains all processed state block-group ozone scores.

Useful validation commands:

```bash
ls o3/pipeline/output/indicators
```

```bash
head o3/pipeline/output/indicators/combined_o3_score.csv
```

```bash
wc -l o3/pipeline/output/indicators/combined_o3_score.csv
```

## Final Output

The main final CSV from this local O3 workflow is:

```text
scripts/o3/pipeline/output/indicators/combined_o3_score.csv
```

This file contains block group IDs and ozone scores.