# Superfund Straw Pipeline Local Workflow

This page documents the local workflow for running and validating the Superfund indicator pipeline using the `indicators` branch.

---

# Objective

The goal of this workflow is to reproduce the EJSCREEN Superfund indicator using the existing local pipeline structure. This page documents the required setup, input data, commands, outputs, validation steps, and troubleshooting notes.

---

# Workflow Overview

1. Review the Superfund pipeline scripts and configuration files.
2. Fetch or locate the required raw Superfund source data.
3. Run preprocessing to standardize the input data.
4. Generate per-state indicator outputs.
5. Concatenate state outputs into a national dataset, if applicable.
6. Validate generated outputs against EJSCREEN / EJAM reference values.
7. Document any errors, fixes, or data limitations.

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