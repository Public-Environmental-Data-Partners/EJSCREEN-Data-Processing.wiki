# RSEI Cell-Level Toxic Releases Reconstruction Workflow

This page documents the development of a Google Cloud / BigQuery workflow for reconstructing the Toxic Releases to Air indicator from cell-level RSEI microdata.

---

# Objective

The existing block-group RSEI datasets present two different issues:

- `2021_2021` RSEI reproduces EJAM values very well, with approximately 0.99 correlation, but appears to use older Census geographies, resulting in many unmatched block groups.
- `2022_2021` RSEI largely resolves the GEOID mismatch by using block groups closer to the EJAM / 2020 Census geography, but the resulting values do not agree well with EJAM.

To investigate this discrepancy, the goal is to reproduce the Toxic Releases to Air indicator directly from the underlying cell-level RSEI data using Google Cloud Storage, BigQuery, and a compiled cell-to-block-group crosswalk.

---

# Workflow Overview

1. Upload the raw 2021 RSEI microdata to Google Cloud Storage.
2. Decompress the dataset in Google Cloud.
3. Load the decompressed microdata into BigQuery.
4. Load the compiled cell-to-block-group crosswalk into BigQuery.
5. Join the crosswalk with the cell-level RSEI data.
6. Aggregate weighted `TOXCONC` values to 2020 Census block groups.
7. Validate Rhode Island results against EJAM / EJSCREEN.
8. Expand the workflow nationally once validated.

---

# Progress

## Step 1: Download Raw Microdata

The raw 2021 RSEI microdata file was downloaded from:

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

File size:

```text
21 GB
```

The initial download was interrupted due to a connection reset. The transfer was resumed using curl's resume option rather than restarting the download:

```text
curl -C - -O http://abt-rsei.s3.amazonaws.com/microdata2021/micro2021_2021.csv.gz
```

The completed file was verified locally with:

```text
ls -lh micro2021_2021.csv.gz
```

Output:

```text
-rw-r--r--  1 victoriagonzalez  staff    21G  micro2021_2021.csv.gz
```

## Step 2: Upload Raw Microdata to Google Cloud Storage

Google Cloud Storage bucket:

```text
rsei-disaggregated
```

A folder was created in the bucket for the raw microdata:

```text
micro2021_2021/
```

The following file was uploaded to Google Cloud Storage:

```text
micro2021_2021.csv.gz
```

Cloud Storage path:

```text
gs://rsei-disaggregated/micro2021_2021/micro2021_2021.csv.gz
```

## Step 3: Decompress the Dataset Using the Google Cloud Bulk Decompress Template
