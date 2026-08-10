# Toxic Releases to Air Pipeline Quick Start Guide

This page provides a concise guide for reconstructing the Toxic Releases to Air indicator from RSEI cell-level microdata using 2020 Census block-group geography.

The final workflow uses Google Cloud Storage and BigQuery because the published RSEI aggregated block-group dataset was found to use geography that was not fully compatible with the 2020 Census block groups used by EJSCREEN. The indicator is therefore reconstructed directly from the underlying cell-level RSEI microdata using EPA's 2020 Census block-group crosswalk.

> **Environment:** Local preparation and command-line steps were developed and tested on macOS using Terminal (`zsh`), `python3`, and the Google Cloud CLI. Large-scale processing is performed using Google Cloud Storage, Dataflow, and BigQuery.

> **Google Cloud configuration:** Replace `<PROJECT_ID>` and `<BUCKET_NAME>` in the commands below with the Google Cloud project and Cloud Storage bucket being used for the reconstruction. During development, the workflow used project `canada-edj` and bucket `gs://rsei-disaggregated/`.

For the investigation that led to this workflow, see [[Toxic Releases to Air Pipeline (Local Development)]].

For detailed cloud setup, troubleshooting, validation, and development history, see [[RSEI Cell‐Level Toxic Releases Reconstruction Workflow (Google Cloud)]].

---

## 1. Required Inputs

The reconstruction requires two primary inputs.

### RSEI Cell-Level Microdata

2021 RSEI microdata:

```text
micro2021_2021.csv.gz
```

The compressed source dataset is approximately:

```text
20.7 GiB
```

### 2020 Census Block-Group Crosswalks

Six EPA crosswalk files are used:

```text
conus_blockgroup_xwalk_2020_area.csv
alaska_blockgroup_xwalk_2020_area.csv
hawaii_blockgroup_xwalk_2020_area.csv
puertorico_blockgroup_xwalk_2020_area.csv
guam_blockgroup_xwalk_2020_area.csv
americansomoa_blockgroup_xwalk_2020_area.csv
```

These files associate RSEI grid cells with 2020 Census block groups and provide the spatial weighting variables required for reconstruction.

---

## 2. Compile the National Crosswalk

From the crosswalk working directory, combine the six regional crosswalk files:

```bash
python3 compile_crosswalk.py
```

The resulting national file is:

```text
crosswalk_2020.csv
```

Expected output:

```text
17,887,690 rows
```

Expected schema:

```text
Grid,X,Y,ID,IntArea,P_T_C,P_C_T,P_CP_T,P_CHH_T
```

---

## 3. Upload Inputs to Google Cloud Storage

Upload the compiled Census crosswalk:

```bash
gcloud storage cp \
  crosswalk_2020.csv \
  gs://<BUCKET_NAME>/crosswalk_2020/
```

Upload the compressed RSEI microdata:

```bash
gsutil cp \
  micro2021_2021.csv.gz \
  gs://<BUCKET_NAME>/micro2021_2021/
```

Verify the uploads:

```bash
gcloud storage ls \
  gs://<BUCKET_NAME>/crosswalk_2020/
```

```bash
gcloud storage ls \
  gs://<BUCKET_NAME>/micro2021_2021/
```

---

## 4. Decompress the RSEI Microdata in Google Cloud

The RSEI microdata must be decompressed before loading into BigQuery.

Use the Google Cloud Dataflow:

```text
Bulk Decompress Files on Cloud Storage
```

template.

Configure the job with:

```text
Input:
gs://<BUCKET_NAME>/micro2021_2021/micro2021_2021.csv.gz

Output:
gs://<BUCKET_NAME>/micro2021_2021/decompressed/

Temporary location:
gs://<BUCKET_NAME>/temp/
```

The workflow was successfully tested using the Dataflow region:

```text
northamerica-northeast2
```

After the job completes, confirm that the decompressed CSV is available in the output directory.

---

## 5. Create the BigQuery Dataset

Set the active Google Cloud project if needed:

```bash
gcloud config set project <PROJECT_ID>
```

Create a BigQuery dataset for the reconstruction:

```bash
bq mk rsei_cell_reconstruction
```

The main tables used by the workflow are:

```text
crosswalk_2020
micro2021_2021
national_blockgroup_toxicity
```

---

## 6. Load the National Crosswalk into BigQuery

Run:

```bash
bq load \
  --source_format=CSV \
  --skip_leading_rows=1 \
  <PROJECT_ID>:rsei_cell_reconstruction.crosswalk_2020 \
  gs://<BUCKET_NAME>/crosswalk_2020/crosswalk_2020.csv \
  Grid:INTEGER,X:INTEGER,Y:INTEGER,ID:STRING,IntArea:FLOAT,P_T_C:FLOAT,P_C_T:FLOAT,P_CP_T:FLOAT,P_CHH_T:FLOAT
```

Verify the table:

```bash
bq show \
  <PROJECT_ID>:rsei_cell_reconstruction.crosswalk_2020
```

Expected result:

```text
17,887,690 rows
9 columns
```

---

## 7. Load the RSEI Cell-Level Microdata into BigQuery

Run:

```bash
bq load \
  --source_format=CSV \
  <PROJECT_ID>:rsei_cell_reconstruction.micro2021_2021 \
  gs://<BUCKET_NAME>/micro2021_2021/decompressed/micro2021_2021.csv \
  GridCode:INTEGER,X:INTEGER,Y:INTEGER,ReleaseNumber:INTEGER,ChemicalNumber:INTEGER,FacilityNumber:INTEGER,Media:INTEGER,Conc:FLOAT,ToxConc:FLOAT,Score:FLOAT,CTConc:FLOAT,NCTConc:FLOAT,Pop:FLOAT
```

Verify the table:

```bash
bq show \
  <PROJECT_ID>:rsei_cell_reconstruction.micro2021_2021
```

Expected result from the completed 2021 workflow:

```text
1,076,304,549 rows
13 columns
```

---

## 8. Reconstruct Block-Group Toxicity Values

The validated reconstruction formula is:

```text
TOXCONC × P_T_C
```

where:

- `ToxConc` is the cell-level toxicity-weighted concentration; and
- `P_T_C` is the crosswalk weighting variable used to allocate cell-level toxicity to the intersecting Census block group.

Run the national reconstruction in BigQuery:

```sql
CREATE OR REPLACE TABLE
`<PROJECT_ID>.rsei_cell_reconstruction.national_blockgroup_toxicity`
AS
SELECT
    c.ID AS block_group_geoid,
    SUBSTR(c.ID, 1, 2) AS state_fips,
    SUM(m.ToxConc * c.P_T_C) AS reconstructed_toxconc
FROM `<PROJECT_ID>.rsei_cell_reconstruction.crosswalk_2020` c
JOIN `<PROJECT_ID>.rsei_cell_reconstruction.micro2021_2021` m
ON c.Grid = m.GridCode
AND c.X = m.X
AND c.Y = m.Y
GROUP BY
    block_group_geoid,
    state_fips;
```

This produces one reconstructed Toxic Releases value for each Census block group.

---

## 9. Run Quality Assurance Checks

Check for missing, negative, and zero-valued scores:

```sql
SELECT
    COUNT(*) AS total_blockgroups,
    COUNTIF(reconstructed_toxconc IS NULL) AS null_scores,
    COUNTIF(reconstructed_toxconc < 0) AS negative_scores,
    COUNTIF(reconstructed_toxconc = 0) AS zero_scores
FROM `<PROJECT_ID>.rsei_cell_reconstruction.national_blockgroup_toxicity`;
```

Expected results from the completed 2021 reconstruction:

```text
Total block groups: 240,789
NULL scores: 0
Negative scores: 0
Zero scores: 78
```

Check geographic coverage:

```sql
SELECT
    COUNT(DISTINCT state_fips) AS jurisdictions
FROM `<PROJECT_ID>.rsei_cell_reconstruction.national_blockgroup_toxicity`;
```

Expected result:

```text
56 jurisdictions
```

Check for duplicate GEOIDs:

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(DISTINCT block_group_geoid) AS unique_geoids
FROM `<PROJECT_ID>.rsei_cell_reconstruction.national_blockgroup_toxicity`;
```

Expected result:

```text
Total rows:    240,789
Unique GEOIDs: 240,789
```

---

## 10. Export the National Results

Export the reconstructed table to Cloud Storage:

```bash
bq extract \
  --destination_format=CSV \
  <PROJECT_ID>:rsei_cell_reconstruction.national_blockgroup_toxicity \
  gs://<BUCKET_NAME>/temp/national_blockgroup_toxicity.csv
```

Download the CSV locally:

```bash
gcloud storage cp \
  gs://<BUCKET_NAME>/temp/national_blockgroup_toxicity.csv \
  toxic_releases_air/gcloud_workflow/
```

Final output:

```text
toxic_releases_air/gcloud_workflow/national_blockgroup_toxicity.csv
```

Expected records:

```text
240,789 Census block groups
```

---

## Optional: Rhode Island Validation

The reconstruction methodology was validated using Rhode Island before national execution.

The validated formulation:

```text
TOXCONC × P_T_C
```

produced:

```text
Matched block groups: 792
Pearson correlation: 1.000
Mean absolute error: 0.0158
Median absolute error: 0.0052
RMSE: 0.0422
```

For the full validation procedure and comparison of candidate weighting formulations, see:

[[RSEI Cell‐Level Toxic Releases Reconstruction Workflow (Google Cloud)]]

---

## Final Output

The primary output from the completed reconstruction is:

```text
toxic_releases_air/gcloud_workflow/national_blockgroup_toxicity.csv
```

The completed 2021 reconstruction contained:

```text
240,789 Census block groups
56 U.S. jurisdictions
0 missing scores
0 duplicate GEOIDs
```

---

## Pipeline Summary

```text
RSEI Cell-Level Microdata
        +
2020 Census Block-Group Crosswalk
        ↓
Google Cloud Storage
        ↓
Cloud Decompression
        ↓
BigQuery
        ↓
Join by RSEI Grid Cell
        ↓
TOXCONC × P_T_C
        ↓
Aggregate by 2020 Census Block Group
        ↓
National Toxic Releases Indicator
        ↓
QA/QC + Export
```

---

## Detailed Documentation

For the initial local pipeline, GEOID mismatch investigation, and reasoning that led to cell-level reconstruction, see:

[[Toxic Releases to Air Pipeline (Local Development)]]

For Google Cloud setup, Dataflow troubleshooting, weighting-method investigation, Rhode Island validation, national reconstruction, and detailed QA/QC, see:

[[RSEI Cell‐Level Toxic Releases Reconstruction Workflow (Google Cloud)]]