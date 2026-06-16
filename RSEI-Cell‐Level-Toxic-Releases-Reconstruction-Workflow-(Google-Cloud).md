# RSEI Cell-Level Toxic Releases Reconstruction Workflow

This page documents the development of a Google Cloud / BigQuery workflow for reconstructing the Toxic Releases to Air indicator from cell-level RSEI microdata.

---

# Objective

The goal of this workflow is to reproduce the Toxic Releases to Air indicator used in EJSCREEN directly from the underlying RSEI cell-level microdata. Rather than relying on pre-aggregated block-group products, this workflow reconstructs the indicator using a compiled cell-to-block-group crosswalk to produce values compatible with 2020 Census block groups.

The existing block-group RSEI datasets present two different issues:

- `2021_2021` RSEI reproduces EJAM values very well (approximately 0.99 correlation), but appears to use older Census geographies, resulting in many unmatched block groups.
- `2022_2021` RSEI largely resolves the GEOID mismatch by using 2020 Census block groups, but the resulting values do not agree well with EJAM.

To investigate this discrepancy, the workflow reconstructs the indicator directly from the underlying RSEI cell-level data using Google Cloud Storage, BigQuery, and a compiled cell-to-block-group crosswalk.

---

# Workflow Overview

1. Upload the raw 2021 RSEI microdata to Google Cloud Storage.
2. Decompress the dataset in Google Cloud.
3. Load the decompressed microdata into BigQuery.
4. Compile and load the cell-to-block-group crosswalk into BigQuery.
5. Join the crosswalk with the cell-level RSEI data.
6. Aggregate weighted `TOXCONC` values to 2020 Census block groups.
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

Google Cloud SDK was installed locally using Homebrew.

Authentication was completed using:

```bash
gcloud init
```

The default project was configured as:

```text
canada-edj
```

Cloud Storage access was verified by listing the project bucket:

```bash
gcloud storage ls gs://rsei-disaggregated/
```

BigQuery access was also verified.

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

The initial browser-based upload was interrupted multiple times due to connection failures.

To improve reliability, the upload was restarted using the Google Cloud CLI:

```bash
gcloud storage cp micro2021_2021.csv.gz gs://rsei-disaggregated/micro2021_2021/
```

The CLI performs a resumable parallel upload, making it more suitable for transferring large (>20 GB) datasets.

---

## Step 4: Decompress Dataset


---
