# Superfund Straw Pipeline Workflow

This page documents the local macOS workflow used to run the Superfund (`superfund`) indicator pipeline. The workflow was first validated using Rhode Island (`RI`) before being successfully executed across all supported U.S. jurisdictions (50 states, the District of Columbia, and Puerto Rico).

## System Information

- OS: macOS
- Shell: `zsh`
- Terminal: macOS Terminal
- Python version used: Python 3.10
- Python command used: `/Library/Frameworks/Python.framework/Versions/3.10/bin/python3`
- Git branch: `indicators`

# Objective

The goal of this workflow is to reproduce the EJSCREEN Superfund indicator using the existing local pipeline structure. This page documents the required setup, input data, commands, outputs, validation steps, and troubleshooting notes.

---

# Workflow Overview

1. Review the Superfund pipeline scripts and configuration files.
2. Fetch the raw Superfund source data.
3. Run preprocessing to prepare the canonical geodatabase.
4. Generate Rhode Island indicator outputs.
5. Validate the Rhode Island outputs against EJAM.
6. Execute the workflow nationally.
7. Verify successful national execution through QA/QC.

---

# Starting Directory

From the repository root:

```bash
cd scripts
```
---

# Step 1: Fetch Raw Superfund Data

The raw Superfund National Priorities List (NPL) boundary dataset is downloaded using the shared `fetch_raw.py` utility. The download location and source URL are defined in `superfund_config.json`.

Command:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 fetch_raw.py --indicator superfund --mode local
```

Output summary:

```text
SUMMARY:
  total: 1
  succeeded: 1
  failed: 0
  skipped: 0
  filename: NPL_Boundaries.zip
  destination: scripts/superfund/pipeline/downloads/raw_npl_boundaries/NPL_Boundaries.zip
  bytes_downloaded: 20731097
  status: uploaded
  message: download successful
```

The downloaded file can be verified using:

```bash
ls -lh superfund/pipeline/downloads/raw_npl_boundaries/
```

Expected output:

```text
NPL_Boundaries.zip
```

---

# Step 2: Run Preprocessing

The preprocessing script extracts the downloaded NPL boundary ZIP archive into a canonical local geodatabase (`.gdb`) that is used by the indicator script. This ensures the indicator always reads from a consistent input location regardless of the development environment.

Command:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 superfund/superfund_preprocess.py local
```

Output:

```text
Canonical Superfund .gdb path:
superfund/pipeline/preprocessed_input/npl_boundaries/NPL_Boundaries.gdb
```

The extracted geodatabase can be verified using:

```bash
ls -lh superfund/pipeline/preprocessed_input/npl_boundaries/
```

Expected output:

```text
NPL_Boundaries.gdb
```

---

# Step 3: Generate State-Level Indicator

As with the other indicator workflows, the pipeline was first tested using Rhode Island before scaling to additional states.

Command:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 superfund/superfund_indicator.py local --state RI
```

During execution, the following warning was produced:

```text
RuntimeWarning: organizePolygons() received a polygon with more than 100 parts.
The processing may be really slow.
```

This warning originates from the underlying geospatial library (`pyogrio`) while reading complex polygon geometries. The workflow completed successfully despite the warning and no further action was required.

The workflow generated the following outputs:

```text
superfund/pipeline/output/indicators/RI/

├── block_site_distances.csv
├── targeted_block_groups.csv
└── final_bg_scores.csv
```

The final Rhode Island scores can be verified using:

```bash
head -5 superfund/pipeline/output/indicators/RI/final_bg_scores.csv
```

Example output:

```text
block_group_geoid,superfund_score
440030222022,0.1256
440030207022,0.2624
440030219021,0.1173
440070133002,0.0
```

At this stage, the local Superfund workflow has successfully generated Rhode Island block-group level scores and is ready for validation against the published EJSCREEN/EJAM values before being scaled nationally.

---

# Step 4: Validate Rhode Island Output

Once the Rhode Island Superfund scores were generated, the results were validated against the published EJAM Superfund (`proximity.npl`) values using the repository validation utilities.

First, an EJAM subset containing only the Superfund indicator was generated.

Command:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 utilities/validation/ejam2csv.py \
  --state RI \
  --path utilities/validation/output \
  --data-type superfund
```

Output:

```text
utilities/validation/output/RI/ejam_superfund_subset.csv
```

The generated Superfund scores were then compared against the EJAM reference values.

Command:

```bash
/Library/Frameworks/Python.framework/Versions/3.10/bin/python3 utilities/validation/compareScores2Ejam.py \
  --state RI \
  --file-ejam utilities/validation/output/RI/ejam_superfund_subset.csv \
  --score-ejam proximity.npl \
  --file-b superfund/pipeline/output/indicators/RI/final_bg_scores.csv \
  --score-new superfund_score \
  --out utilities/validation/output/RI/RI_compare_ejam_superfund_subset_to_weighted_scores.png
```

### Validation Results

| Metric | Result |
|--------|-------:|
| EJAM unique block groups | 792 |
| Pipeline unique block groups | 792 |
| Matched block groups | 792 |
| Rows used for statistics | 785 |
| Rows excluded due to missing EJAM values | 7 |
| Mean Absolute Difference (MAD) | 0.00827 |
| Median Absolute Difference | 0.0008 |
| RMSE | 0.03685 |
| Pearson Correlation | 0.999627 |

The validation demonstrated excellent agreement between the generated Superfund scores and the published EJAM values. All Rhode Island block groups matched successfully, with only seven rows excluded because the EJAM dataset contained missing (`NaN`) values. The extremely high Pearson correlation and very small error statistics confirm that the local Superfund workflow accurately reproduces the published EJSCREEN Superfund indicator.

The validation workflow also generated the following outputs:

```text
utilities/validation/output/RI/matched_rows_superfund.csv
utilities/validation/output/RI/RI_compare_ejam_superfund_subset_to_weighted_scores.png
utilities/validation/output/RI/RI_map_superfund_ejam_new_diff.png
```

Following successful Rhode Island validation, the workflow was scaled nationally.

---

# Step 5: Execute National Workflow

After successfully validating the workflow in Rhode Island, the Superfund pipeline was executed for all supported U.S. jurisdictions.

### Download 2020 TIGER Block Groups

The Superfund workflow requires the 2020 Census TIGER block-group boundaries for each jurisdiction. These were downloaded using the shared fetch utility.

```bash
for STATE in AL AK AZ AR CA CO CT DE DC FL GA HI ID IL IN IA KS KY LA ME MD MA MI MN MS MO MT NE NV NH NJ NM NY NC ND OH OK OR PA RI SC SD TN TX UT VT VA WA WV WI WY PR; do
  python3 fetch_raw.py \
    --indicator shared \
    --download tiger_bg_2020 \
    --state "$STATE" \
    --mode local
done
```

Previously downloaded files (such as Rhode Island and California) were automatically skipped.

---

### Run the Superfund Indicator Nationally

The indicator was then executed sequentially for every supported jurisdiction.

```bash
for STATE in AL AK AZ AR CA CO CT DE DC FL GA HI ID IL IN IA KS KY LA ME MD MA MI MN MS MO MT NE NV NH NJ NM NY NC ND OH OK OR PA RI SC SD TN TX UT VT VA WA WV WI WY PR; do
  echo "Running $STATE"
  python3 superfund/superfund_indicator.py local --state "$STATE"
done
```

The workflow completed successfully for all jurisdictions. During processing, `pyogrio` emitted warnings regarding large multipart polygons (`organizePolygons()`), but these were warnings only and did not interrupt execution or affect the output.

---

### Verify National Outputs

The national run was verified by confirming that output directories and final score files were produced for every supported jurisdiction.

```bash
find superfund/pipeline/output/indicators -name final_bg_scores.csv | wc -l
```

Output:

```
52
```

This confirms that final indicator outputs were generated for all supported jurisdictions (50 states, District of Columbia, and Puerto Rico).

The output directories included:

```
AK  AL  AR  AZ  CA  CO  CT  DC  DE  FL  GA  HI  IA  ID  IL  IN
KS  KY  LA  MA  MD  ME  MI  MN  MO  MS  MT  NC  ND  NE  NH  NJ
NM  NV  NY  OH  OK  OR  PA  PR  RI  SC  SD  TN  TX  UT  VA  VT
WA  WI  WV  WY
```

---

### Output Summary

Each jurisdiction produced a `final_bg_scores.csv` file containing one score for every Census block group within that jurisdiction.

Example output sizes:

| Jurisdiction | Block Groups |
|--------------|-------------:|
| Alaska (AK) | 504 |
| California (CA) | 25,607 |
| Florida (FL) | 13,388 |
| New York (NY) | 16,070 |
| Ohio (OH) | 9,472 |
| Pennsylvania (PA) | 10,173 |
| Rhode Island (RI) | 792 |
| Texas (TX) | 18,638 |
| Puerto Rico (PR) | 2,555 |
| Wyoming (WY) | 457 |

The successful execution of all 52 jurisdictions demonstrates that the Superfund pipeline scales beyond the Rhode Island validation case and can produce complete national indicator outputs using the updated workflow.

---

# Step 6: National QA/QC

The national execution was verified by confirming that:

- Output directories were produced for every supported jurisdiction.
- Each jurisdiction generated a `final_bg_scores.csv` file.
- A total of **52** final output files were created (50 states, the District of Columbia, and Puerto Rico).
- Output row counts were consistent with the expected number of Census block groups for each jurisdiction.

This confirms that the Superfund workflow successfully completed for every supported jurisdiction and produced a complete set of state-level indicator outputs suitable for downstream validation and analysis.

---

# Final Outcome

The Superfund pipeline was successfully implemented, validated, and executed nationally using the `indicators` branch.

The completed workflow includes:

- Downloading the EPA National Priorities List (NPL) boundary dataset.
- Extracting the canonical geodatabase used by the indicator pipeline.
- Generating Rhode Island block-group scores for initial validation.
- Validating the generated scores against the published EJAM Superfund (`proximity.npl`) indicator.
- Executing the workflow successfully across all supported U.S. jurisdictions.
- Verifying that outputs were generated for all 52 supported jurisdictions (50 states, the District of Columbia, and Puerto Rico).

The Rhode Island validation demonstrated excellent agreement with the published EJAM values (Pearson correlation = **0.999627**), providing confidence that the updated workflow accurately reproduces the published Superfund indicator.

This page now serves as the reference workflow for running the Superfund indicator locally using the `indicators` branch.
