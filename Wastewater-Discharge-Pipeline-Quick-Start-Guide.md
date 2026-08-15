# Wastewater Discharge Pipeline Quick Start Guide

This page provides a concise guide for executing the completed Wastewater Discharge indicator pipeline locally. It is intended as a quick reference for users who want to run the pipeline without the investigation history, prototype development, troubleshooting notes, or detailed implementation discussion.

> **Environment:** This workflow was developed and tested on macOS using Terminal (`zsh`), `python3`, and the project virtual environment. Commands are shown for this environment.

For detailed methodology, implementation history, validation results, and development notes, see the [[Wastewater Discharge Indicator Implementation]].

---

## 1. Start in the Scripts Directory

From the repository root:

    cd scripts

Activate the project virtual environment:

    source .venv/bin/activate

The terminal prompt should now begin with:

    (.venv)

Run all remaining commands from the `scripts` directory with this environment active.

---

## 2. Preprocess EPA Water Geographic Microdata

The wastewater indicator uses EPA Water Geographic Microdata containing modeled toxicity-weighted concentrations associated with NHDPlus flowlines.

The standard workflow reads the onsite and offsite Water Geographic Microdata archives from the pipeline download directory.

For the default 2021 reporting year:

    python3 wastewater/wastewater_microdata_preprocess.py --year 2021

The preprocessing workflow:

- streams the EPA Water Geographic Microdata from the compressed archives;
- filters records to the selected reporting year;
- validates NHDPlus COMIDs;
- aggregates modeled concentrations by COMID; and
- writes the COMID-level Parquet input and QA outputs.

> **Production methodology:** The final Wastewater Discharge indicator uses the modeled offsite wastewater concentration (`offsite_toxconc`) for the proximity calculation. Onsite and combined concentration fields are retained in the intermediate dataset for QA and future investigation.

---

## 3. Prepare the 21 NHDPlus Regions

The national workflow uses all 21 conterminous U.S. NHDPlus Vector Processing Units (VPUs):

    01 02 03N 03S 03W 04 05 06 07 08 09
    10L 10U 11 12 13 14 15 16 17 18

Each VPU must be downloaded, preprocessed, and joined with the Water Geographic Microdata.

Run:

    for VPU in 01 02 03N 03S 03W 04 05 06 07 08 09 10L 10U 11 12 13 14 15 16 17 18; do
      echo "Processing VPU $VPU"

      python3 wastewater/fetch_nhdplus.py \
        --vpu "$VPU"

      python3 wastewater/wastewater_nhdplus_preprocess.py \
        --vpu "$VPU"

      python3 wastewater/wastewater_model_flowlines.py \
        --vpu "$VPU" \
        --year 2021
    done

This workflow:

1. downloads the regional NHDPlus inputs;
2. joins NHD flowline geometry with the required NHDPlus attributes;
3. joins modeled wastewater concentrations to the flowlines using COMID; and
4. produces a modeled flowline dataset for each VPU.

---

## 4. Confirm Census Block Weights

The proximity calculation requires 2020 Census block population-weight files under:

    shared/pipeline/preprocessed_input/census_block_weights_2020/

For example:

    census_block_weights_2020_RI.csv

For national execution, the required block-weight files must be available for all supported CONUS jurisdictions.

---

## 5. Run the Wastewater Indicator

`wastewater_indicator.py` is the main execution entry point for the final indicator-generation stage. The Water Geographic Microdata and regional NHDPlus modeled-flowline preprocessing steps described above must be completed first.

### Single-State Run

Example for Rhode Island:

    python3 wastewater/wastewater_indicator.py \
      local \
      --state RI \
      --year 2021

### National Run

To process all supported CONUS jurisdictions:

    python3 wastewater/wastewater_indicator.py \
      local \
      --year 2021

If the standard combined national modeled-flowline dataset for the selected year does not already exist, the orchestrated workflow constructs it from the regional modeled-flowline inputs before executing the state proximity calculations.

For example, `--year 2021` uses:

    wastewater/pipeline/preprocessed_input/modeled_flowlines/
    wastewater_flowlines_conus_2021_positive.parquet

and `--year 2022` would use:

    wastewater/pipeline/preprocessed_input/modeled_flowlines/
    wastewater_flowlines_conus_2022_positive.parquet

The national workflow processes:

    48 conterminous states + District of Columbia = 49 jurisdictions

For testing or custom execution, `wastewater_proximity.py` can also be run directly with either a regional `--vpu` input or an explicit `--flowlines` GeoParquet.

---

## 6. What the Proximity Workflow Calculates

For each jurisdiction, the pipeline:

1. identifies Census blocks within 10 km of modeled wastewater flowlines;
2. calculates block-to-flowline distances;
3. applies inverse-distance proximity weighting;
4. combines the proximity weight with the modeled wastewater concentration;
5. sums nearby flowline contributions for each Census block;
6. applies Census block population weights; and
7. aggregates the weighted values to Census block groups.

The primary output for each jurisdiction is:

    wastewater/pipeline/output/indicators/{STATE}/final_bg_scores.csv

For example:

    wastewater/pipeline/output/indicators/RI/final_bg_scores.csv

---

## 7. Run National QA/QC

After national execution, run:

    python3 wastewater/wastewater_national_qa.py

This summarizes:

- jurisdictions processed;
- Census block-group counts;
- minimum, maximum, mean, and median scores;
- zero-valued scores;
- missing values; and
- state-level score summaries.

The completed national workflow produced:

    49 jurisdictions
    238,193 Census block groups
    0 missing indicator values

QA outputs are written to:

    wastewater/pipeline/output/qa/wastewater_national_summary.csv
    wastewater/pipeline/output/qa/wastewater_national_summary.txt

---

## 8. Quick Verification

Confirm that all jurisdiction outputs were generated:

    find wastewater/pipeline/output/indicators \
      -name "final_bg_scores.csv" | wc -l

Expected result:

    49

Preview a state output:

    head wastewater/pipeline/output/indicators/RI/final_bg_scores.csv

Confirm that the Rhode Island output exists:

    ls -lh wastewater/pipeline/output/indicators/RI/final_bg_scores.csv

---

## Optional: Build the National Modeled-Flowline Dataset Manually

The indicator orchestrator handles the standard national workflow, but the regional modeled-flowline outputs can also be combined explicitly:

    python3 wastewater/wastewater_combine_flowlines.py \
      --year 2021

The default output filename is generated from the selected year:

    wastewater/pipeline/preprocessed_input/modeled_flowlines/
    wastewater_flowlines_conus_<year>_positive.parquet

For example, `--year 2021` produces:

    wastewater/pipeline/preprocessed_input/modeled_flowlines/
    wastewater_flowlines_conus_2021_positive.parquet

The corresponding QA output is also year-specific:

    wastewater/pipeline/preprocessed_input/modeled_flowlines/
    wastewater_flowlines_conus_<year>_positive_qa.json

This step is useful for QA or when the combined national flowline dataset needs to be rebuilt independently.

---

## Optional: Validate a State Output

The completed wastewater indicator was validated against the historical reference Wastewater Discharge indicator.

For detailed validation commands, results, and discussion of the final offsite-only methodology, see:

[[Wastewater Discharge Indicator Implementation]]

The Rhode Island validation produced strong agreement with the historical reference:

    Pearson correlation: 0.951
    Spearman correlation: 0.933

---

## Final Outputs

The primary outputs are the state-level Census block-group indicator files:

    wastewater/pipeline/output/indicators/{STATE}/final_bg_scores.csv

A complete national run produces one `final_bg_scores.csv` file for each of the 49 supported CONUS jurisdictions.

---

## Pipeline Summary

    EPA Water Geographic Microdata
            ↓
    Aggregate Concentrations by COMID
            ↓
    21 Regional NHDPlus Datasets
            ↓
    Modeled Wastewater Flowlines
            ↓
    National Modeled Flowline Dataset
            ↓
    10 km Spatial Proximity Calculation
            ↓
    Population Weighting
            ↓
    Census Block-Group Scores
            ↓
    National QA/QC

---

## Detailed Documentation

For source-data investigation, methodology, implementation decisions, prototype development, national refactoring, QA/QC results, validation statistics, and development history, see:

[[Wastewater Discharge Indicator Implementation]]