# RSEI Cell-Level Toxic Releases Reconstruction Workflow (Google Cloud)

This page documents the development of a Google Cloud / BigQuery workflow for reconstructing the Toxic Releases to Air indicator from cell-level RSEI microdata.

This workflow was developed after the initial local Toxic Releases pipeline revealed systematic GEOID mismatches between the published RSEI aggregated block-group dataset and the 2020 Census geography used by EJSCREEN. Rather than attempting to reconcile incompatible geographies, this workflow reconstructs the indicator directly from the underlying RSEI cell-level microdata.

---

# Objective

The goal of this workflow is to reproduce the Toxic Releases to Air indicator used in EJSCREEN directly from the underlying RSEI cell-level microdata. Rather than relying on pre-aggregated block-group products, this workflow reconstructs the indicator using a compiled cell-to-block-group crosswalk to produce values compatible with 2020 Census block groups.

The existing block-group RSEI datasets present two different issues:

- `2021_2021` RSEI reproduces EJAM values very well (approximately 0.99 correlation), but appears to use older Census geographies, resulting in many unmatched block groups.
- `2022_2021` RSEI largely resolves the GEOID mismatch by using 2020 Census block groups, but the resulting values do not agree well with EJAM.

To investigate this discrepancy, the workflow reconstructs the indicator directly from the underlying RSEI cell-level data using Google Cloud Storage, BigQuery, and a compiled cell-to-block-group crosswalk.

Related documentation:

- **[[Toxic Releases to Air Pipeline (Local Development)]]** – documents the investigation that identified the source geography issue and motivated this reconstruction workflow.

---

# Workflow Overview

1. Upload the raw 2021 RSEI microdata to Google Cloud Storage.
2. Decompress the dataset in Google Cloud.
3. Load the decompressed microdata into BigQuery.
4. Compile and load the cell-to-block-group crosswalk into BigQuery.
5. Join the crosswalk with the cell-level RSEI data.
6. Evaluate candidate aggregation methods and reconstruct weighted `TOXCONC` values at the 2020 Census block-group level.
7. Validate Rhode Island results against EJAM / EJSCREEN.
8. Expand the workflow nationally once validated.

---

# Progress

## Step 1: Download Raw Microdata

Source dataset:

```text
http://abt-rsei.s3.amazonaws.com/microdata2021/micro2021_2021.csv.gz
```

Local working directory:

```text
scripts/toxic_releases_air/gcloud_workflow/
```

Downloaded file:

```text
micro2021_2021.csv.gz
```

Approximate file size:

```text
20.7 GiB
```

The initial download was interrupted due to a network connection reset. Rather than restarting the transfer, the download was successfully resumed using:

```bash
curl -C - -O http://abt-rsei.s3.amazonaws.com/microdata2021/micro2021_2021.csv.gz
```

The completed download was verified locally using:

```bash
ls -lh micro2021_2021.csv.gz
```

---

## Step 2: Configure Google Cloud

Homebrew was installed to enable installation of the Google Cloud SDK.

The Google Cloud SDK was installed and authenticated using:

```bash
gcloud init
```

The default project was configured as:

```text
canada-edj
```

Cloud Storage access was verified:

```bash
gcloud storage ls gs://rsei-disaggregated/
```

BigQuery access was also verified.

A new BigQuery dataset was created:

```text
rsei_cell_reconstruction
```

This dataset will contain all tables required for reconstructing the RSEI indicator.

---

## Step 3: Upload Raw Microdata to Cloud Storage

Google Cloud Storage bucket:

```text
gs://rsei-disaggregated
```

Destination folder:

```text
micro2021_2021/
```

The initial browser upload failed multiple times due to interrupted network connections.

To improve reliability, the upload was restarted using the Google Cloud CLI. An initial upload using gcloud storage cp failed during the parallel composite upload stage. The upload was repeated using gsutil, which completed successfully using a resumable upload.

Upload command:

```bash
gsutil cp micro2021_2021.csv.gz gs://rsei-disaggregated/micro2021_2021/
```

The uploaded object was verified using:

```bash
gcloud storage ls gs://rsei-disaggregated/micro2021_2021/

gcloud storage ls -L gs://rsei-disaggregated/micro2021_2021/micro2021_2021.csv.gz
```

Uploaded object:

```text
gs://rsei-disaggregated/micro2021_2021/micro2021_2021.csv.gz
```

Verified object size:

```text
20.75 GiB
```
---

## Step 4: Compile and Upload the 2020 Census Block Group Crosswalk

The RSEI microdata is provided at the individual grid-cell level. To reconstruct block-group level toxicity values, a national 2020 Census block-group crosswalk is required. This crosswalk identifies every Census block group intersecting each RSEI grid cell along with the area-based weighting variables used during aggregation.

### Download Crosswalk Files

The following six EPA crosswalk files were downloaded from:

```text
https://gaftp.epa.gov/rsei/Census_XWalks/2020_Census_Geographies/
```

Downloaded datasets:

- conus_blockgroup_xwalk_2020_area.csv
- alaska_blockgroup_xwalk_2020_area.csv
- hawaii_blockgroup_xwalk_2020_area.csv
- puertorico_blockgroup_xwalk_2020_area.csv
- guam_blockgroup_xwalk_2020_area.csv
- americansomoa_blockgroup_xwalk_2020_area.csv

The CONUS crosswalk download was interrupted during transfer and successfully resumed using:

```bash
curl -C - -O https://gaftp.epa.gov/rsei/Census_XWalks/2020_Census_Geographies/conus_blockgroup_xwalk_2020_area.csv
```

### Compile National Crosswalk

A Python utility (`compile_crosswalk.py`) was created to combine the six regional 2020 Census block-group crosswalk files into a single national dataset.

Script location:

```text
scripts/toxic_releases_air/gcloud_workflow/crosswalk/compile_crosswalk.py
```

The script performs the following steps:

1. Reads each of the six regional 2020 Census block-group crosswalk files individually using pandas.
2. Concatenates the six datasets into a single national DataFrame.
3. Reports the number of rows read from each input file.
4. Exports the compiled dataset as `crosswalk_2020.csv`.
5. Prints the first few rows of the compiled dataset for verification.

Run using:

```bash
python3 compile_crosswalk.py
```

Execution of the compilation script produced the following output:

| Dataset | Rows |
|----------|-------------:|
| American Samoa | 2,282 |
| Guam | 7,713 |
| Hawaii | 51,441 |
| Puerto Rico | 44,008 |
| Alaska | 2,619,575 |
| CONUS | 15,162,671 |

Final compiled dataset:

```text
crosswalk_2020.csv
```

Output statistics:

- Total rows: **17,887,690**
- File size: **979 MB**

The first few rows were inspected using:

```bash
head -5 ../crosswalk_2020.csv
```

to verify that the merged file contained the expected schema:

```text
Grid,X,Y,ID,IntArea,P_T_C,P_C_T,P_CP_T,P_CHH_T
```

These fields contain the spatial intersection and weighting variables that will later be used to allocate cell-level toxicity values to 2020 Census block groups during the BigQuery aggregation workflow.

This approach provides a reproducible method for generating a national crosswalk while allowing each source dataset to be verified independently before export.

### Upload Compiled Crosswalk

The compiled crosswalk was uploaded to Google Cloud Storage:

```bash
gcloud storage cp ../crosswalk_2020.csv gs://rsei-disaggregated/crosswalk_2020/
```

Upload verification:

```bash
gcloud storage ls gs://rsei-disaggregated/crosswalk_2020/
```

Final Cloud Storage object:

```text
gs://rsei-disaggregated/crosswalk_2020/crosswalk_2020.csv
```

---

## Step 5: Configure Dataflow for Cloud Decompression

The Google Cloud **Bulk Decompress Files on Cloud Storage** Dataflow template was selected to decompress the uploaded RSEI microdata directly within Google Cloud Storage. Performing the decompression in the cloud avoids downloading and expanding the 20+ GB compressed dataset locally before importing it into BigQuery.

### Initial Dataflow Configuration

A new Dataflow job was created using the **Bulk Decompress Files on Cloud Storage** template.

Configuration:

**Job name**

```text
decompress-micro2021
```

**Region**

```text
us-central1
```

**Input file**

```text
gs://rsei-disaggregated/micro2021_2021/micro2021_2021.csv.gz
```

**Output directory**

```text
gs://rsei-disaggregated/micro2021_2021/decompressed/
```

**Failure file**

```text
gs://rsei-disaggregated/micro2021_2021/decompressed/failed.csv
```

**Temporary location**

```text
gs://rsei-disaggregated/temp/
```

---

### IAM Permissions

The first attempt to launch the Dataflow job failed because the authenticated user did not have permission to impersonate the Dataflow service account.

Required permission:

```text
iam.serviceAccounts.actAs
```

After the appropriate IAM role was granted, the Dataflow job launched successfully.

---

### Cloud Logging

The initial Dataflow job entered the **Running** state but terminated after several minutes.

To diagnose the failure, Cloud Logging access was requested and subsequently enabled.

Using the Dataflow job logs, the underlying error was identified as:

```text
ZONE_RESOURCE_POOL_EXHAUSTED
```

The logs indicated repeated failures to provision Compute Engine worker instances within the selected region.

Affected zones included:

```text
us-central1-f
us-central1-b
```

Representative log message:

```text
Startup of the worker pool failed to bring up any of the desired workers.

ZONE_RESOURCE_POOL_EXHAUSTED:
The zone does not have enough resources available to fulfill the request.
Try a different zone, or try again later.
```

This demonstrated that the failure was caused by temporary Google Cloud infrastructure capacity rather than an issue with the workflow, permissions, input data, or Cloud Storage configuration.

---

### Regional Retry

Following discussion with the project supervisor, the workflow was rerun using a different Dataflow regional endpoint.

A new job was configured with:

**Job name**

```text
decompress-micro2021-v3
```

**Region**

```text
northamerica-northeast2
```

**Input file**

```text
gs://rsei-disaggregated/micro2021_2021/micro2021_2021.csv.gz
```

**Output directory**

```text
gs://rsei-disaggregated/micro2021_2021/decompressed_v3/
```

**Failure file**

```text
gs://rsei-disaggregated/micro2021_2021/decompressed_v3/failed.csv
```

**Temporary location**

```text
gs://rsei-disaggregated/temp/
```

---

### Successful Decompression

The rerun completed successfully using the `northamerica-northeast2` regional endpoint.

This confirmed that the original failures were caused by temporary Compute Engine resource availability within `us-central1` rather than any issue with the workflow itself.

The decompressed CSV was written to:

```text
gs://rsei-disaggregated/micro2021_2021/decompressed_v3/
```
---

## Step 6: Load Datasets into BigQuery

A new BigQuery dataset was created to store all intermediate tables used during reconstruction:

```text
rsei_cell_reconstruction
```

### Load the National Crosswalk

The compiled national crosswalk was imported from Google Cloud Storage into BigQuery using the command-line interface.

Command:

```bash
bq load \
--source_format=CSV \
--skip_leading_rows=1 \
rsei_cell_reconstruction.crosswalk_2020 \
gs://rsei-disaggregated/crosswalk_2020/crosswalk_2020.csv \
Grid:INTEGER,X:INTEGER,Y:INTEGER,ID:STRING,IntArea:FLOAT,P_T_C:FLOAT,P_C_T:FLOAT,P_CP_T:FLOAT,P_CHH_T:FLOAT
```

After loading completed successfully, the table was verified using:

```bash
bq show rsei_cell_reconstruction.crosswalk_2020
```

and

```bash
bq query --use_legacy_sql=false \
'SELECT * FROM `canada-edj.rsei_cell_reconstruction.crosswalk_2020` LIMIT 5;'
```

The imported table contained:

- **17,887,690 rows**
- **9 columns**
- approximately **1.40 GB**

The schema matched the compiled CSV and contained the expected weighting variables used during later aggregation.

---

### Load the RSEI Cell-Level Microdata

The decompressed RSEI microdata was imported from Cloud Storage into BigQuery.

Command:

```bash
bq load \
--source_format=CSV \
rsei_cell_reconstruction.micro2021_2021 \
gs://rsei-disaggregated/micro2021_2021/decompressed_v3/micro2021_2021.csv \
GridCode:INTEGER,X:INTEGER,Y:INTEGER,ReleaseNumber:INTEGER,ChemicalNumber:INTEGER,FacilityNumber:INTEGER,Media:INTEGER,Conc:FLOAT,ToxConc:FLOAT,Score:FLOAT,CTConc:FLOAT,NCTConc:FLOAT,Pop:FLOAT
```

The resulting table was verified using:

```bash
bq show rsei_cell_reconstruction.micro2021_2021
```

and

```bash
bq query --use_legacy_sql=false \
'SELECT * FROM `canada-edj.rsei_cell_reconstruction.micro2021_2021` LIMIT 5;'
```

The imported dataset contained:

- **1,076,304,549 rows**
- **13 columns**
- approximately **112 GB**

Successful loading confirmed that the decompressed dataset had been imported correctly into BigQuery.

---

## Step 7: Create the Rhode Island Crosswalk Subset

To reduce the amount of data processed during development, the national crosswalk was filtered to include only Rhode Island block groups (FIPS code `44`).

Command:

```sql
CREATE OR REPLACE TABLE
`canada-edj.rsei_cell_reconstruction.ri_crosswalk_2020`
AS
SELECT *
FROM `canada-edj.rsei_cell_reconstruction.crosswalk_2020`
WHERE STARTS_WITH(ID, "44");
```

The resulting table was verified using:

```bash
bq show rsei_cell_reconstruction.ri_crosswalk_2020
```

and

```bash
bq query --use_legacy_sql=false \
'SELECT * FROM `canada-edj.rsei_cell_reconstruction.ri_crosswalk_2020` LIMIT 5;'
```

The Rhode Island subset contained:

- **11,499 rows**

Restricting the workflow to Rhode Island significantly reduces computation time while allowing the aggregation methodology to be validated before scaling nationally.

---

## Step 8: Join the Crosswalk with Cell-Level RSEI Data

The Rhode Island crosswalk was joined with the national RSEI microdata using the shared grid coordinates (`Grid`, `X`, and `Y`). This join associates every RSEI cell intersecting a Rhode Island block group with the corresponding spatial weighting variables required for later aggregation.

Command:

```sql
CREATE OR REPLACE TABLE
`canada-edj.rsei_cell_reconstruction.ri_microdata_joined`
AS
SELECT
    c.ID AS block_group_geoid,
    c.Grid,
    c.X,
    c.Y,
    c.IntArea,
    c.P_T_C,
    c.P_C_T,
    c.P_CP_T,
    c.P_CHH_T,
    m.ReleaseNumber,
    m.ChemicalNumber,
    m.FacilityNumber,
    m.Media,
    m.Conc,
    m.ToxConc,
    m.Score,
    m.CTConc,
    m.NCTConc,
    m.Pop
FROM `canada-edj.rsei_cell_reconstruction.ri_crosswalk_2020` c
JOIN `canada-edj.rsei_cell_reconstruction.micro2021_2021` m
ON c.Grid = m.GridCode
AND c.X = m.X
AND c.Y = m.Y;
```

The joined table was verified using:

```bash
bq show rsei_cell_reconstruction.ri_microdata_joined
```

and

```bash
bq query --use_legacy_sql=false \
'SELECT * FROM `canada-edj.rsei_cell_reconstruction.ri_microdata_joined` LIMIT 5;'
```

The resulting table contained:

- **3,588,970 rows**
- **19 columns**

This table represents the working dataset used for reconstruction. Each row corresponds to a single RSEI grid cell intersecting a Rhode Island Census block group and includes both the cell-level toxicity metrics and the crosswalk weighting variables needed for block-group aggregation.

---

## Step 9: Evaluate Candidate Weighting Formulations

After joining the Rhode Island crosswalk with the national RSEI microdata, the next step was to determine how each RSEI grid cell contributes to the toxicity value of every intersecting Census block group.

### Candidate Formulation 1

The project workflow initially proposed calculating each cell's weighted contribution as:

```text
TOXCONC × P_C_T × P_T_C
```

where:

- `TOXCONC` is the toxicity concentration associated with the RSEI grid cell.
- `P_C_T` is the proportion of the grid cell contained within the Census block group.
- `P_T_C` is the proportion of the Census block group covered by the grid cell.

This formulation was implemented in BigQuery using:

```sql
CREATE OR REPLACE TABLE
`canada-edj.rsei_cell_reconstruction.ri_weighted_toxicity`
AS
SELECT
    block_group_geoid,
    Grid,
    X,
    Y,
    ReleaseNumber,
    ChemicalNumber,
    FacilityNumber,
    Media,
    ToxConc,
    P_C_T,
    P_T_C,
    ToxConc * P_C_T * P_T_C AS weighted_toxconc
FROM `canada-edj.rsei_cell_reconstruction.ri_microdata_joined`;
```

The resulting table was verified using:

```bash
bq show rsei_cell_reconstruction.ri_weighted_toxicity
```

and

```bash
bq query --use_legacy_sql=false \
'SELECT * FROM `canada-edj.rsei_cell_reconstruction.ri_weighted_toxicity` LIMIT 5;'
```

The weighted toxicity table contained:

- **3,588,970 rows**
- **12 columns**

A quality assurance check confirmed that the majority of intersections produced non-zero weighted toxicity values.

```text
Total joined rows:      3,588,970
Positive weighted rows: 3,502,775
```

Although this implementation followed the original workflow description, subsequent validation against the published EJAM Toxic Releases values showed only moderate agreement, indicating that this weighting formulation did not reproduce the published RSEI indicator.

### Candidate Formulation 2

An alternative weighting formulation was then evaluated using only the proportion of each Census block group covered by an RSEI grid cell:

```text
TOXCONC × P_T_C
```

This alternative formulation was found to reproduce the published RSEI Toxic Releases values almost exactly and was therefore adopted for all subsequent aggregation steps.

---

## Step 10: Aggregate Weighted Toxicity by Census Block Group

Following evaluation of the candidate weighting formulations, the block-group toxicity values were reconstructed using the validated aggregation method:

```text
TOXCONC × P_T_C
```

The weighted toxicity contributions were summed across all RSEI grid cells intersecting each Census block group.

The aggregation was performed using:

```sql
CREATE OR REPLACE TABLE
`canada-edj.rsei_cell_reconstruction.ri_blockgroup_toxicity`
AS
SELECT
    block_group_geoid,
    SUM(ToxConc * P_T_C) AS reconstructed_toxconc
FROM `canada-edj.rsei_cell_reconstruction.ri_microdata_joined`
GROUP BY block_group_geoid;
```

The aggregated table was verified using:

```bash
bq show rsei_cell_reconstruction.ri_blockgroup_toxicity
```

and

```bash
bq query --use_legacy_sql=false \
'SELECT *
FROM `canada-edj.rsei_cell_reconstruction.ri_blockgroup_toxicity`
ORDER BY reconstructed_toxconc DESC
LIMIT 10;'
```

The resulting table contained:

- **792 Rhode Island Census block groups**

Summary statistics were computed to verify that the reconstructed values were reasonable prior to comparison with EJAM:

| Statistic | Value |
|-----------|-------:|
| Block groups | 792 |
| Minimum | 17.34 |
| Median | 323.59 |
| Mean | 429.34 |
| Maximum | 7190.58 |

The reconstructed toxicity values exhibited the expected right-skewed distribution, with a relatively small number of block groups containing substantially higher toxicity concentrations than the statewide median.

The reconstructed Rhode Island results were then exported from BigQuery as a CSV for validation against the published EJAM Toxic Releases indicator.

---

## Step 11: Validation Against EJAM

The reconstructed Rhode Island Toxic Releases values were exported from BigQuery and compared against the published EJAM Toxic Releases indicator using the repository validation utilities.

The reconstructed values were exported from BigQuery using:

```bash
bq extract \
--destination_format=CSV \
canada-edj:rsei_cell_reconstruction.ri_blockgroup_toxicity \
gs://rsei-disaggregated/temp/ri_blockgroup_toxicity.csv
```

The exported file was downloaded locally and compared against:

```text
output/RI/ejam_rsei_subset.csv
```

using:

```text
utilities/validation/compareScores2Ejam.py
```

### Candidate Formulation 1

The first reconstruction used:

```text
TOXCONC × P_C_T × P_T_C
```

Validation results:

| Metric | Value |
|--------|-------:|
| Matched block groups | 792 |
| Pearson correlation | 0.664 |
| Mean Absolute Error | 670.872 |
| Median Absolute Error | 622.928 |
| RMSE | 873.908 |

Although this implementation followed the original workflow description, it did not successfully reproduce the published RSEI Toxic Releases values.

### Candidate Formulation 2

A second reconstruction was performed using:

```text
TOXCONC × P_T_C
```

Validation results:

| Metric | Value |
|--------|-------:|
| Matched block groups | 792 |
| Pearson correlation | 1.000 |
| Mean Absolute Error | 0.0158 |
| Median Absolute Error | 0.0052 |
| RMSE | 0.0422 |

The second formulation reproduced the published EJAM Toxic Releases values almost exactly. The remaining differences were attributable only to floating-point precision.

These validation results demonstrate that the published block-group RSEI Toxic Releases indicator is effectively reconstructed using the `P_T_C` weighting variable alone.

With the reconstruction methodology validated for Rhode Island, the workflow is now ready to be scaled to all U.S. states using the same BigQuery pipeline.

---

## Step 12: National Reconstruction

Following successful validation of the Rhode Island reconstruction workflow, the same methodology was applied nationally using the full 2021 RSEI microdata and the compiled 2020 Census block-group crosswalk.

Rather than processing one state at a time, the reconstruction was performed directly in BigQuery by joining the national crosswalk table with the national RSEI microdata table and aggregating toxicity values for every Census block group in the United States and U.S. territories.

The validated reconstruction formula was:

```text
TOXCONC × P_T_C
```

The national reconstruction was performed using the following BigQuery query:

```sql
CREATE OR REPLACE TABLE
`canada-edj.rsei_cell_reconstruction.national_blockgroup_toxicity`
AS
SELECT
    c.ID AS block_group_geoid,
    SUBSTR(c.ID, 1, 2) AS state_fips,
    SUM(m.ToxConc * c.P_T_C) AS reconstructed_toxconc
FROM `canada-edj.rsei_cell_reconstruction.crosswalk_2020` c
JOIN `canada-edj.rsei_cell_reconstruction.micro2021_2021` m
ON c.Grid = m.GridCode
AND c.X = m.X
AND c.Y = m.Y
GROUP BY
    block_group_geoid,
    state_fips;
```

Prior to executing the query, a BigQuery dry run was performed to estimate the amount of data processed:

```bash
bq query --use_legacy_sql=false --dry_run
```

The dry run estimated approximately:

```text
35.3 GB
```

of data would be processed.

The production query completed successfully and created the table:

```text
rsei_cell_reconstruction.national_blockgroup_toxicity
```

The resulting table contained:

- **240,789 Census block groups**
- All U.S. states
- U.S. territories (American Samoa, Guam, Northern Mariana Islands, Puerto Rico, and the U.S. Virgin Islands)

To verify the output, summary statistics were computed for every state:

```sql
SELECT
    state_fips,
    COUNT(*) AS blockgroups,
    MIN(reconstructed_toxconc) AS min_toxconc,
    AVG(reconstructed_toxconc) AS mean_toxconc,
    MAX(reconstructed_toxconc) AS max_toxconc
FROM `canada-edj.rsei_cell_reconstruction.national_blockgroup_toxicity`
GROUP BY state_fips
ORDER BY state_fips;
```

These summary statistics confirmed that reconstructed toxicity values were successfully generated for every state and territory included in the national crosswalk.

### Export National Results

The final reconstructed national dataset was exported from BigQuery to Google Cloud Storage using:

```bash
bq extract \
--destination_format=CSV \
canada-edj:rsei_cell_reconstruction.national_blockgroup_toxicity \
gs://rsei-disaggregated/temp/national_blockgroup_toxicity.csv
```

The exported file was downloaded locally using:

```bash
gcloud storage cp \
gs://rsei-disaggregated/temp/national_blockgroup_toxicity.csv \
toxic_releases_air/gcloud_workflow/
```

Final output:

```text
scripts/toxic_releases_air/gcloud_workflow/national_blockgroup_toxicity.csv
```

Output characteristics:

- File size: **8.0 MB**
- Records: **240,789 Census block groups**

The successful completion of the national reconstruction demonstrates that the validated BigQuery workflow can reproduce the RSEI Toxic Releases indicator directly from the underlying 2021 RSEI cell-level microdata using the compiled 2020 Census block-group crosswalk. This workflow provides a reproducible, scalable method for generating updated Toxic Releases indicators compatible with the current 2020 Census geography.

## Step 13: National Quality Assurance

Following completion of the national reconstruction, several quality assurance checks were performed to verify the integrity of the resulting dataset before integration into the Toxic Releases workflow.

### Dataset Integrity

The reconstructed national table was checked for missing, duplicate, and invalid values.

```sql
SELECT
    COUNT(*) AS total_blockgroups,
    COUNTIF(reconstructed_toxconc IS NULL) AS null_scores,
    COUNTIF(reconstructed_toxconc < 0) AS negative_scores,
    COUNTIF(reconstructed_toxconc = 0) AS zero_scores
FROM `canada-edj.rsei_cell_reconstruction.national_blockgroup_toxicity`;
```

Results:

| Metric | Value |
|--------|------:|
| Total block groups | 240,789 |
| NULL scores | 0 |
| Negative scores | 0 |
| Zero scores | 78 |

No missing or invalid toxicity values were identified.

---

### Geographic Coverage

The reconstructed dataset contains results for all jurisdictions represented within the 2020 Census crosswalk.

```sql
SELECT COUNT(DISTINCT state_fips)
```

Results:

| Jurisdictions | Value |
|--------------|------:|
| States and territories | 56 |

---

### Duplicate GEOID Check

To verify that exactly one toxicity value was produced for every Census block group, the total number of rows was compared against the number of unique block-group GEOIDs.

Results:

| Metric | Value |
|--------|------:|
| Total rows | 240,789 |
| Unique GEOIDs | 240,789 |

This confirms that every Census block group appears exactly once in the final dataset.

---

### Distribution Check

Summary statistics were computed to verify that the reconstructed toxicity values exhibited the expected national distribution.

| Statistic | Value |
|-----------|------:|
| Minimum | 0.0 |
| First Quartile | 114.59 |
| Median | 611.74 |
| Mean | 4634.83 |
| Maximum | 4,511,716.96 |

The reconstructed values exhibit the expected right-skewed distribution characteristic of environmental toxicity indicators, with a relatively small number of highly industrialized block groups contributing the largest toxicity values.

---

### Rhode Island Verification

As a final validation step, the Rhode Island subset was extracted from the national reconstruction and compared against the independently validated Rhode Island workflow.

The reconstructed Rhode Island summary statistics matched the standalone reconstruction, confirming that the national workflow reproduced the validated state-level results without modification.

These quality assurance checks indicate that the national reconstruction completed successfully and produced a complete, internally consistent dataset suitable for downstream integration into the EJSCREEN Toxic Releases pipeline.

---

## Relationship to Local Pipeline

The initial Toxic Releases local pipeline remains documented as part of the project's development history. That workflow successfully reproduced the published RSEI aggregated dataset and ultimately demonstrated that the remaining discrepancies originated from the source geography rather than the pipeline implementation.

The Google Cloud reconstruction workflow builds directly on those findings by reconstructing the indicator from the underlying RSEI cell-level microdata using the official 2020 Census block-group crosswalk. This approach eliminates the GEOID inconsistencies present in the published aggregated datasets while maintaining compatibility with the current EJSCREEN geography.

---

# Final Outcome

The Google Cloud reconstruction workflow reproduces the EJSCREEN Toxic Releases to Air indicator directly from the 2021 RSEI cell-level microdata using the official 2020 Census block-group crosswalk.

The workflow:

- reproduces the Rhode Island EJAM values with essentially exact agreement,
- scales efficiently to all 240,789 Census block groups across 56 U.S. jurisdictions,
- resolves the GEOID inconsistencies present in the published aggregated RSEI datasets, and
- provides a reproducible foundation for future updates using newer RSEI releases.

All commands, SQL queries, intermediate tables, validation procedures, and quality assurance checks are documented within this page so the reconstruction can be reproduced or extended in future RSEI updates.