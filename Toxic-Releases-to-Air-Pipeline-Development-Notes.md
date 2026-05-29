# Toxic Releases to Air Pipeline Development Notes

This page documents the ongoing development of a local pipeline for the Toxic Releases to Air indicator using the `indicators` branch.

The initial goal is to reproduce the 2021 EJSCREEN Toxic Releases to Air dataset and later support updating the workflow to newer releases (e.g., 2023).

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

# Current Development Status

## Progress Update: Initial Data Ingestion and Preprocessing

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

## Progress Update: Indicator Development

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

### Current Status

The following components are now functioning:

- Source dataset ingestion completed
- Data preprocessing completed
- Rhode Island indicator generation completed
- State-level output creation implemented

## Progress Update: National Execution

### National Run

The indicator script was successfully executed for all 50 states and the District of Columbia.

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

### Puerto Rico Records

A row-count check was performed following the national indicator run.

The source dataset contains block groups with FIPS prefix `72`, corresponding to Puerto Rico. The current implementation outputs 50 states + DC only.

```text
Puerto Rico rows: 2,594
```
### Row Count Check

The source dataset contained:

```text
220,334 rows
```

The concatenated output contained:

```text
217,740 rows
```

The difference was traced to Puerto Rico records (FIPS `72`), which are present in the source dataset but are not currently included in the state output mapping.

## Progress Update: Concatenation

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

After correcting the column name, concatenation completed successfully.

Command:

```bash
python3 shared/indicator_concat.py toxic_releases_air/pipeline/output/indicators toxic_releases_air
```

Output:

```text
Success! Saved 217740 rows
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

### Current Status

The following components are now functioning:

- Source dataset ingestion completed
- Data preprocessing completed
- Rhode Island indicator generation completed
- National indicator generation completed
- State-level output creation completed
- National concatenation completed

### Next Step

Compare the generated output against the existing EJSCREEN Toxic Releases to Air dataset and determine what additional validation steps are required.

# Overall Project Status

Completed:

- Source dataset investigation
- Data ingestion
- Preprocessing workflow
- Rhode Island testing
- National execution
- National concatenation

Outstanding:

- Validation against EJSCREEN outputs
- Decision regarding Puerto Rico inclusion
- Integration into repository conventions and final review