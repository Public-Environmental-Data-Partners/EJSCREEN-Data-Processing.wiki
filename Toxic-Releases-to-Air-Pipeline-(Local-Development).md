# Toxic Releases to Air Pipeline (Local Development)

This page documents the development of the initial local implementation of the Toxic Releases to Air indicator. During validation, differences between the RSEI source geography and the 2020 Census geography used by EJSCREEN were identified. These findings ultimately motivated the development of a new Google Cloud/BigQuery reconstruction workflow, which successfully reproduces the EJSCREEN Toxic Releases indicator using the underlying RSEI cell-level microdata and 2020 Census block groups. Although the local pipeline successfully reproduced the published RSEI values for matched block groups, validation ultimately showed that the source-aggregated dataset was incompatible with the 2020 Census geography used by EJSCREEN. This page documents that investigation and the reasoning that led to the cloud-based reconstruction workflow.

The initial goal was to reproduce the 2021 EJSCREEN Toxic Releases to Air dataset and later support updating the workflow to newer releases (e.g., 2023).

The workflow is expected to follow a similar structure to the PM2.5 pipeline:

1. Fetch or read raw source data
2. Preprocess and standardize columns
3. Generate per-state outputs
4. Concatenate national outputs
5. Validate against EJSCREEN outputs

---

# Reference Materials

## EPA EJSCREEN Technical Documentation

Relevant documentation describing the Toxic Releases to Air indicator:

https://www.epa.gov/system/files/documents/2024-07/ejscreen-tech-doc-version-2-3.pdf

---

## Initial Exploration Notebook

Initial exploratory notebook used for testing and validation:

https://colab.research.google.com/drive/1_LoFeskZLJvLJXX3ppeGc-vqRN0VHPDZ

---

# Initial Findings

The exploratory notebook indicates that the workflow is substantially simpler than the O3 pipeline.

The source data already appears to be aggregated at the Census block-group level and includes toxicity-weighted air concentration values.

Important columns identified so far:

```text
GEOID
TOXCONC
```

The source dataset referenced in the notebook:

```text
http://abt-rsei.s3.amazonaws.com/microdata2021/shapefiles/censusmicroblockgroup2021_2021_aggregated.zip
```

---

# Proposed Pipeline Structure

A tentative directory structure for the new pipeline:

```text
scripts/
└── toxic_releases_air/
    ├── toxic_releases_air_config.py
    ├── toxic_releases_air_config.json
    ├── toxic_releases_air_preprocess.py
    ├── toxic_releases_air_indicator.py
    └── readme.md
```

---

# Proposed Workflow

## Step 1: Read Source Data

Read the 2021 RSEI aggregated block-group dataset.

Potential tools:
- `geopandas`
- `pandas`

Expected source columns:
- `GEOID`
- `TOXCONC`

---

## Step 2: Preprocess Data

Standardize the dataset into a simplified CSV containing:

```text
block_group_geoid,toxic_releases_air
```

Potential output:

```text
toxic_releases_air/pipeline/preprocessed/2021_toxic_releases_air.csv
```

---

## Step 3: Generate Per-State Outputs

Split the national dataset into per-state outputs using state FIPS codes derived from GEOIDs.

Expected output structure:

```text
toxic_releases_air/pipeline/output/indicators/RI/final_bg_scores.csv
```

---

## Step 4: Concatenate National Outputs

Use the shared concatenation utility to combine all state outputs into a national CSV.

Expected final output:

```text
toxic_releases_air/pipeline/output/indicators/combined_toxic_releases_air_score.csv
```

---

# Development History

## Initial Data Ingestion and Preprocessing

### Source Dataset Validation

A preliminary preprocess script was created and tested successfully.

The script reads the 2021 RSEI aggregated block-group dataset directly from:

```text
http://abt-rsei.s3.amazonaws.com/microdata2021/shapefiles/censusmicroblockgroup2021_2021_aggregated.zip
```

The dataset loaded successfully with:

```text
220,334 rows
18 columns
```

Relevant columns identified:

```text
GEOID
TOXCONC
```

Example output:

```text
GEOID         TOXCONC
010059505002  40.940399
010059505001  47.410400
010059502001  52.004601
```

### Preprocessing

A preprocessing script was developed to:

1. Read the source dataset
2. Select relevant columns
3. Rename columns to match repository conventions
4. Export a simplified CSV

Output columns:

```text
block_group_geoid
toxic_releases_air
```

Output file:

```text
toxic_releases_air/pipeline/preprocessed/2021_toxic_releases_air.csv
```

Successful output:

```text
Saved 220334 rows to:
toxic_releases_air/pipeline/preprocessed/2021_toxic_releases_air.csv
```

## Indicator Development

### Rhode Island Test

An initial indicator script was developed and tested using Rhode Island (`RI`).

Command:

```bash
python3 toxic_releases_air/toxic_releases_air_indicator.py local --state RI
```

Output:

```text
RI: wrote 815 rows to
toxic_releases_air/pipeline/output/indicators/RI/final_bg_scores.csv
```

The Rhode Island output contained 815 block groups.

Example output:

```text
block_group_geoid,toxic_releases_air
440090512012,433.5010071
440090512023,422.428009
440090509011,1023.9500122
```

## National Execution

### National Run

The indicator script was successfully executed for all 50 states, the District of Columbia, and Puerto Rico.

Command:

```bash
python3 toxic_releases_air/toxic_releases_air_indicator.py local
```
Results:

- All 50 states completed successfully
- District of Columbia (`DC`) completed successfully
- No execution errors were encountered
- Per-state `final_bg_scores.csv` files were generated

Example outputs:

```text
CA: wrote 23212 rows
TX: wrote 15811 rows
NY: wrote 15464 rows
RI: wrote 815 rows
DC: wrote 450 rows
```

### Puerto Rico Inclusion

A row-count discrepancy was initially observed following the national execution.

The source dataset contained:

```text
220,334 rows
```

while the combined national output contained:

```text
217,740 rows
```

Investigation showed that the missing records corresponded to Puerto Rico block groups (FIPS prefix `72`).

A total of:

```text
2,594 Puerto Rico records
```

were present in the source dataset but were not being processed because Puerto Rico was not included in the state mapping used by the indicator script.

After adding:

```python
"PR": "72"
```

to the state mapping, the Puerto Rico output was successfully generated:

```text
PR: wrote 2594 rows to
toxic_releases_air/pipeline/output/indicators/PR/final_bg_scores.csv
```

The national indicator run and concatenation were then repeated.

Final output:

```text
220,334 rows
```

This matches the number of records in the preprocessed dataset, confirming that Puerto Rico is now included in the national output.

## Concatenation

### National Concatenation

The shared concatenation utility was tested against the Toxic Releases to Air outputs.

Initial attempt:

```bash
python3 shared/indicator_concat.py toxic_releases_air/pipeline/output/indicators toxic_releases_air_score
```

This failed because the state-level outputs contained the column:

```text
toxic_releases_air
```

rather than:

```text
toxic_releases_air_score
```

After correcting the column name, the concatenation completed successfully.

Command:

```bash
python3 shared/indicator_concat.py toxic_releases_air/pipeline/output/indicators toxic_releases_air
```

Output:

```text
Success! Saved 220334 rows
```

Final output:

```text
toxic_releases_air/pipeline/output/indicators/combined_toxic_releases_air.csv
```

Example output:

```text
block_group_geoid,toxic_releases_air
500019603002,47.7872009
500019603001,45.8818016
500019610002,72.4228973
```

## Validation

### EJAM Validation Investigation

To support validation of the Toxic Releases to Air pipeline, the EJAM API response structure was examined.

Initial investigation showed that Toxic Releases to Air is represented in EJAM using the `rsei` field naming convention. Relevant EJAM fields include:

```text
rsei
avg.rsei
state.avg.rsei
```

To support validation, a local modification was made to `ejam2csv.py` to allow extraction of `rsei` values from the EJAM API response.

Command:

```bash
python3 utilities/validation/ejam2csv.py --state RI --path output --data-type rsei
```

Output:

```text
Wrote 792 rows × 10 columns to output/RI/ejam_rsei_subset.csv
```

### Rhode Island Validation

The Rhode Island Toxic Releases to Air output was compared against the corresponding EJAM `rsei` values.

Pipeline output:

```text
toxic_releases_air/pipeline/output/indicators/RI/final_bg_scores.csv
```

Reference output:

```text
output/RI/ejam_rsei_subset.csv
```

Validation results:

```text
EJAM rows: 792
Pipeline rows: 815
Matched rows: 739

Percent matched relative to EJAM: 93.3%
Percent matched relative to pipeline: 90.7%

Mean absolute difference: 15.18
RMSE: 94.70
Correlation: 0.992
```

Example matched records:

```text
rsei        toxic_releases_air
1650.0863   1650.920044
266.5812     266.639008
288.7171     288.734985
1592.8694   1594.750000
1707.7050   1708.050049
```

### Interpretation

The validation results demonstrate strong agreement between the generated Toxic Releases to Air values and the EJAM reference values.

A small number of block groups were present in only one dataset. Initial inspection suggests that these differences may be related to differences in block-group identifiers or census geography versions, not issues with the indicator generation process.

### Investigation of Unmatched Block Groups

Following the Rhode Island validation, an investigation was conducted to better understand the block groups that appeared in only one dataset.

A comparison of unmatched EJAM and pipeline GEOIDs revealed that many records were not completely unrelated. Instead, they frequently shared the same state, county, and census tract identifiers while differing only in the final block-group numbering.

Examples include:

```text
EJAM:      440050401041
           440050401042
           440050401051
           440050401052
           440050401053

Pipeline:  440050401031
           440050401032
           440050401033
           440050401034
           440050401035
           440050401036
```

and

```text
EJAM:      440070003011
           440070003012
           440070003021
           440070003022
           440070003023
           440070003024

Pipeline:  440070003001
           440070003002
           440070003003
           440070003004
           440070003005
           440070003006
```

Similar patterns were observed for several additional unmatched block groups.

These findings suggest that the unmatched records may not be the result of errors in the Toxic Releases to Air calculations. Instead, the evidence points toward possible differences in Census geography vintages, block-group definitions, or GEOID coding conventions between the RSEI source dataset and the EJAM reference dataset.

The exact source of these discrepancies remains unresolved. Additional validation using other states is planned to determine whether similar patterns occur elsewhere.

### Additional Validation: Pennsylvania

The Pennsylvania validation produced a correlation comparable to the Rhode Island results, suggesting strong agreement between matched records despite the lower match rate.

The same unmatched-GEOID pattern observed in Rhode Island was present in Pennsylvania, providing additional evidence that the discrepancy may be related to geography definitions rather than indicator calculations.

Examples:

```text
EJAM:      420010308011
           420010308012
           420010308021
           420010308022
           420010308031
           420010308032

Pipeline:  420010308001
           420010308002
           420010308003
           420010308004

```

Results:

```text
EJAM rows: 10,173
Pipeline rows: 9,740
Matched rows: 8,382

Percent matched relative to EJAM: 82.4%
Percent matched relative to pipeline: 86.1%

Correlation: 0.9897
```

The same pattern was observed in Rhode Island and Pennsylvania. Unmatched EJAM block groups frequently shared identical state, county, and tract identifiers with generated outputs, differing only in the final block-group numbering.

### TIGER/Line Check

A TIGER/Line check was conducted for one Rhode Island unmatched tract using the 2020 Census block-group shapefile:

```text
shared/pipeline/downloads/tiger_lines/2020/bg/tl_2020_44_bg.zip
```
For the selected tract, the EJAM-only GEOIDs were present in TIGER 2020, while the corresponding RSEI/pipeline GEOIDs were not.

```text
GEOID          TIGER 2020   RSEI source
440050401041   True         False
440050401042   True         False
440050401051   True         False
440050401031   False        True
440050401032   False        True
440050401033   False        True
```
This suggests that the unmatched block groups are potentially caused by differences between the RSEI source geography and the TIGER 2020/EJAM geography, rather than an error introduced by the Toxic Releases to Air pipeline.

### RSEI Source Verification

To determine whether the unmatched GEOIDs originated from the pipeline implementation or from the source data itself, selected Rhode Island GEOIDs were checked directly against the preprocessed RSEI dataset.

Results:

```text
GEOID          Exists in RSEI Source
440050401041   False
440050401042   False
440050401051   False
440050401031   True
440050401032   True
440050401033   True
```

This confirms that the GEOIDs appearing in the generated output originate directly from the RSEI source dataset rather than being introduced by the Toxic Releases to Air pipeline.

Combined with the TIGER/Line investigation, this suggests that the observed mismatches may be caused by differences between the geography used in the RSEI source dataset and the geography used by TIGER 2020 and EJAM. 

# Final Status Summary

## Completed

The following components have been successfully implemented and tested:

- Source dataset identification and acquisition
- Data ingestion from the 2021 RSEI aggregated block-group dataset
- Data preprocessing and standardization
- Rhode Island prototype testing
- National execution for all 50 states, the District of Columbia, and Puerto Rico
- State-level output generation
- National output concatenation
- Initial validation against EJAM `rsei` values
- Development documentation and workflow tracking

## Key Outputs

Preprocessed dataset:

```text
toxic_releases_air/pipeline/preprocessed/2021_toxic_releases_air.csv
```

Rows:

```text
220,334
```

National concatenated output:

```text
toxic_releases_air/pipeline/output/indicators/combined_toxic_releases_air.csv
```

Rows:

```text
220,334
```

## Final Assessment

The Toxic Releases to Air pipeline is functioning end-to-end and is capable of:

```text
Source Data
→ Preprocessing
→ State Outputs
→ National Outputs
→ Concatenation
→ Validation
```

## Final Outcome

During development, validation identified systematic GEOID mismatches between the RSEI aggregated block-group dataset and the 2020 Census geography used by EJSCREEN. Investigation demonstrated that these discrepancies originated from the source RSEI aggregated dataset rather than from the pipeline implementation.

Rather than attempting to reconcile incompatible block-group geographies, development shifted toward reconstructing the Toxic Releases indicator directly from the underlying RSEI cell-level microdata using Google Cloud Storage, BigQuery, and the official 2020 Census block-group crosswalk.

The reconstructed workflow successfully reproduced the Rhode Island EJAM values with essentially exact agreement before being scaled nationally to all U.S. states and territories.

This page documents the investigation and validation process that ultimately led to the cloud-based reconstruction workflow.

The finalized implementation is documented here:

**[[RSEI Cell‐Level Toxic Releases Reconstruction Workflow (Google Cloud)]]**