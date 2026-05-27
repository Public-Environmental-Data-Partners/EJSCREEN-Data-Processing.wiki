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

- Initial exploratory notebook reviewed
- Candidate source dataset identified
- Candidate source columns identified
- Pipeline architecture planning in progress
- Development scripts not yet implemented