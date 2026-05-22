# PM2.5 Straw Pipeline Local Workflow

This page documents the local macOS workflow used to run the PM2.5 (`pm25`) indicator pipeline for Rhode Island (`RI`) validation and later extended national execution across all available states.

## System Information

- OS: macOS
- Shell: `zsh`
- Terminal: macOS Terminal
- Python command used: `python3`
- Git branch: `indicators`

---

# Starting Directory

From the repository root:

```bash
cd scripts
```

---

# Step 1: Fetch PM2.5 Raw Data

```bash
python3 fetch_raw.py --indicator pm25 --mode local
```

Expected result:
- Downloads the national PM2.5 dataset
- Stores the compressed raw file in:

```text
pm25/pipeline/downloads/2020/
```

Expected output:

```text
filename: 2020_pm25_daily_average.txt.gz
```

---

# Step 2: Preprocess PM2.5 Data

```bash
python3 pm25/pm25_preprocess.py local
```

Expected output includes annual average concentration minimum and maximum values.

Example:

```text
Annual average concentration min=3.288573770491803 max=25.61210655737705
```

---

# Step 3: Convert EJAM Output to CSV (RI Validation)

```bash
python3 utilities/validation/ejam2csv.py --state RI --path output --data-type pm25
```

Expected output:

```text
Wrote 792 rows × 10 columns to output/RI/ejam_pm25_subset.csv
```

Output file:

```text
output/RI/ejam_pm25_subset.csv
```

---

# Step 4: Run PM2.5 Validation Workflow

```bash
bash pm25/run_state_validation.sh RI local output/RI/ejam_pm25_subset.csv
```

Expected validation outputs include:

```text
Matched ids (inner join): 792
Pearson r: 1
```

Additional example metrics:

```text
Mean absolute difference: 1.15924e-05
RMSE: 3.40476e-05
```

Validation output files:

```text
utilities/validation/output/RI/matched_rows_pm25.csv
utilities/validation/output/RI/RI_compare_ejam_pm25_subset_to_final_bg_scores.png
utilities/validation/output/RI/RI_map_pm25_ejam_new_diff.png
```

---

# Step 5: Run PM2.5 Indicator Nationally

Run the PM2.5 indicator without specifying a state:

```bash
python3 pm25/pm25_indicator.py local
```

Expected result:

```text
Completed PM2.5 block-group indicator generation for 49 states
```

Per-state outputs are written to:

```text
pm25/pipeline/output/indicators/
```

Each state directory contains:

```text
final_bg_scores.csv
```

---

# Step 6: Concatenate National Outputs

```bash
python3 shared/indicator_concat.py pm25/pipeline/output/indicators pm25_score
```

Expected output:

```text
pm25/pipeline/output/indicators/combined_pm25_score.csv
```

Example success message:

```text
Success! Saved 238193 rows to:
pm25/pipeline/output/indicators/combined_pm25_score.csv
```

---

# Step 7: Inspect Final Output

Preview the combined CSV:

```bash
head pm25/pipeline/output/indicators/combined_pm25_score.csv
```

Expected columns:

```text
block_group_geoid,pm25
```

Example rows:

```text
500019601001,5.820185792349727
500019601002,5.820185792349727
```

Count rows:

```bash
wc -l pm25/pipeline/output/indicators/combined_pm25_score.csv
```

---

# Final Output

The primary final CSV generated from the national PM2.5 workflow is:

```text
pm25/pipeline/output/indicators/combined_pm25_score.csv
```

This file contains block group GEOIDs and PM2.5 scores for all processed states.

---

# Notes

The PM2.5 workflow is structurally very similar to the O3 workflow:

1. Fetch raw national data
2. Preprocess tract-level values
3. Generate block-group indicator scores
4. Validate against EJAM outputs
5. Run nationally
6. Concatenate state outputs into a single national CSV

Shared block-weight CSVs stored in:

```text
shared/pipeline/preprocessed_input/census_block_weights_2020/
```

were reused from the O3 workflow for the national PM2.5 execution.