# Wastewater Discharge Proximity Workflow (Development)

This page documents the investigation, development, and implementation of the Wastewater Discharge proximity indicator for the PEDP redevelopment of EPA EJScreen.

Unlike the existing Straw Pipeline pages, which document completed workflows, this page records the methodology used to reconstruct the indicator from publicly available datasets and EPA documentation. As development progresses, this page will evolve into the complete reference for reproducing the workflow.

---

# Objective

The objective of this work is to reproduce the EJScreen Wastewater Discharge indicator using publicly available source data while matching the methodology described in the official EJScreen Technical Documentation.

The final workflow should:

- identify the required source datasets;
- preprocess all inputs into a consistent format;
- calculate proximity-based wastewater exposure scores;
- generate Census block-group level outputs;
- validate results against EJAM / EJSCREEN reference values; and
- support national execution using the shared PEDP pipeline framework.

---

# Indicator Overview

The Wastewater Discharge indicator measures potential human health impacts from toxic chemical releases to surface water.

According to the EJScreen Technical Documentation, the indicator is based on:

- toxicity-weighted concentrations generated using EPA's Risk-Screening Environmental Indicators (RSEI) model;
- National Hydrography Dataset (NHD) stream segments;
- inverse-distance weighting from nearby stream segments; and
- population-weighted aggregation from Census blocks to Census block groups.

Unlike the Toxic Releases to Air indicator, which directly aggregates toxicity-weighted concentrations to block groups, the Wastewater Discharge indicator is fundamentally a proximity-based indicator similar to:

- Superfund
- Hazardous Waste
- RMP Facility Proximity
- Traffic Proximity

This distinction significantly affects both the required source data and the computational workflow.

---

# Official EJScreen Methodology

The EJScreen Technical Documentation describes the indicator as follows:

- RSEI is used to estimate toxicity-weighted chemical concentrations within surface waters.
- Results are indexed to National Hydrography Dataset (NHD) flowlines.
- Stream segments within 10 km of Census block centroids contribute to the score.
- Each contribution is weighted by inverse distance.
- Block-level scores are population weighted to produce final block-group scores.

These methodological descriptions provide the target workflow that the PEDP implementation seeks to reproduce.

---

# Development Goals

The primary goals of this investigation are:

1. Identify the publicly available wastewater source datasets.
2. Determine how EPA stores wastewater release information.
3. Understand how toxicity values are linked to releases.
4. Reconstruct the relationship between facilities, releases, chemicals, and NHD flowlines.
5. Design preprocessing steps compatible with the shared pipeline framework.
6. Implement a reproducible proximity workflow.
7. Validate generated scores against EJAM.

---

# Data Investigation

## Investigation 1: Public Release Data

The RSEI Public Release Data package (`RSEIv2312_Public_Release_Data.zip`) was downloaded and inspected.

Contents included:

```
category_data
chemical_data
elements_data
facility_data
media_data
naics_data
offsite_data
releases_data
submissions_data
```

The archive contains relational tables describing facilities, chemicals, releases, submissions, and associated RSEI scores.

Although these datasets provide the core release information used by RSEI, they do not contain downstream Water Geographic Microdata, modeled stream-segment results, or NHD flowline outputs.

---

## Investigation 2: EPA FTP Structure

The EPA RSEI FTP directory was systematically explored.

Directories investigated included:

```
Current_Version/
Older_Versions/
Public_Release_Data/
Aggregated_Grid_Cell/
Disaggregated_Grid_Cell/
RSEI_Queries/
Shapefiles/
```

The same investigation was repeated using the archived Version 2.3.11 (RY2021) release.

The FTP structure provides:

- Public Release Data
- Air Geographic Microdata
- Grid-cell shapefiles
- Query databases

However, no standalone Water Geographic Microdata datasets or NHD flowline result tables were identified.

---

## Investigation 3: RSEI Queries Package

Because the EPA documentation continued to reference Water Geographic Microdata, the RSEI Queries package was investigated to determine whether the missing wastewater flowline information was embedded within the Microsoft Access databases.

The package contains four Microsoft Access databases:

```
rsei_queries_v2312.accdb
rsei_data1_v2312.accdb
rsei_data2_v2312.accdb
rsei_data3_v2312.accdb
```

Initial inspection was performed using `mdbtools` on macOS to examine table schemas and exported data. The databases were subsequently opened in Microsoft Access on Windows to inspect the saved SQL queries directly.

---

## Database Structure

### rsei_queries_v2312.accdb

This database contains only saved Microsoft Access queries and no data tables.

Example queries include:

```
qryResultsByFacilityYearAndMedia
qryResultsByFacilityYearAndChemical
qryResultsByChemicalYearAndMedia
qryResultsByIndustryYearAndMedia
qryResultsByStateYearMediaAndChemical
qryResultsByYearAndMedia
qryTrendAnnual13
qryTrendStateAndMedia13
```

These queries generate summary reports at different aggregation levels (facility, chemical, industry, state, region, and year).

---

### rsei_data1_v2312.accdb

Contains lookup and facility information including:

```
Category
Chemical
Facility
Media
NAICSCode
Offsite
PFAS
Names
```

Inspection of the **Facility** and **Offsite** tables revealed several fields related to wastewater routing, including:

```
FinalCOMID
FinalReach
WaterReleases

NearCOMID
AssignedCOMID
NearReach
AssignedReach
```

These fields indicate that facilities and off-site wastewater destinations have already been associated with National Hydrography Dataset (NHD) flowlines.

---

### rsei_data2_v2312.accdb

Contains a single table:

```
Elements
```

This table stores the precomputed RSEI outputs associated with each release, including:

```
PoundsPT
Hazard
HazardC
HazardNC
Score
CScore
NCScore
```

These values represent toxicity-weighted release quantities and RSEI scores that have already been calculated by the RSEI model.

---

### rsei_data3_v2312.accdb

Contains:

```
Releases
Submissions
```

The **Releases** table includes wastewater-related fields such as:

```
Media
OffsiteNumber
WaterSequenceNum
ReleaseNumber
```

These fields provide identifiers linking releases to wastewater pathways but do not contain modeled flowline concentrations.

---

## Investigation of Saved Access Queries

Each query contained within `rsei_queries_v2312.accdb` was opened and reviewed in Microsoft Access.

Although the queries summarize RSEI results at different geographic and reporting levels, they all operate on the same relational database structure by joining combinations of:

```
Facility
Submissions
Releases
Elements
Chemical
Media
NAICSCode
```

Typical calculations consist only of aggregating values already present within the **Elements** table:

```
SUM(PoundsPT)

SUM(Hazard)

SUM(HazardC)

SUM(HazardNC)

SUM(Score)

SUM(CScore)

SUM(NCScore)
```

No query performs any spatial processing, hydrologic routing, inverse-distance calculations, or toxicity modeling.

Furthermore, none of the queries reference wastewater routing fields such as:

```
FinalCOMID
NearCOMID
AssignedCOMID
FinalReach
AssignedReach
WaterSequenceNum
ReachCode
```

or any Water Geographic Microdata tables.

Instead, the queries simply summarize results that have already been produced by earlier stages of the RSEI modeling process.

---

## Interpretation

The investigation demonstrates that the Microsoft Access databases distributed with the RSEI Queries package are intended for reporting and data exploration rather than reproducing the underlying wastewater modeling workflow.

The presence of fields such as:

```
FinalCOMID
AssignedCOMID
NearCOMID
WaterSequenceNum
```

indicates that wastewater releases have already been linked to National Hydrography Dataset (NHD) flowlines prior to distribution.

However, the actual flowline-level modeling results referenced throughout the EPA documentation—including the Water Geographic Microdata datasets (`NHDMicroResults_Onsite` and `NHDMicroResults_Offsite`)—are not present within the distributed databases.

The saved Access queries therefore operate exclusively on previously computed outputs and provide no information regarding how the Water Geographic Microdata were originally generated.

---

# Current Findings

The investigation now establishes the following:

- The public RSEI relational databases contain facility, release, chemical, and toxicity information required to summarize wastewater releases.
- The databases include identifiers linking facilities and off-site wastewater destinations to NHD flowlines (e.g., `FinalCOMID`, `AssignedCOMID`, and `NearCOMID`).
- The Releases table contains `WaterSequenceNum`, indicating that wastewater releases were assigned unique identifiers during the RSEI modeling process.
- The Elements table stores toxicity-weighted quantities and RSEI scores that have already been calculated.
- None of the distributed Microsoft Access queries perform wastewater transport modeling or generate toxicity-weighted concentrations.
- The Water Geographic Microdata described in the EPA documentation are not contained within the publicly distributed RSEI Queries package.

Taken together, these findings strongly suggest that the Water Geographic Microdata are generated during an earlier internal stage of the RSEI modeling workflow and subsequently used to populate the relational databases distributed through the RSEI Queries package. Consequently, the principal remaining challenge in reproducing the EJScreen Wastewater Discharge indicator is identifying the original Water Geographic Microdata (or an equivalent reproducible source) that links wastewater releases to modeled NHD flowline concentrations.

---

# Repository Investigation

This section will document any reusable code, preprocessing logic, or existing workflows identified within the PEDP repository.

(To be completed.)

---

# Workflow Design

This section will document the final computational workflow once the Access queries and underlying methodology have been fully reconstructed.

(To be completed.)

---

# Validation

This section will document comparisons against EJAM outputs, summary statistics, maps, and validation results.

(To be completed.)

---

# Final Workflow

Once development is complete, this section will provide the complete reproducible workflow, including:

- required downloads;
- preprocessing;
- indicator generation;
- national execution;
- validation; and
- expected outputs.
