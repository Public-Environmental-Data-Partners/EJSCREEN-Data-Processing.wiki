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

Because EPA documentation repeatedly references Water Geographic Microdata, the RSEI Queries package was investigated.

The package contains four Microsoft Access databases:

```
rsei_queries_v2312.accdb
rsei_data1_v2312.accdb
rsei_data2_v2312.accdb
rsei_data3_v2312.accdb
```

These databases were inspected using `mdbtools`.

### rsei_queries_v2312.accdb

This database contains saved Microsoft Access queries but no user data tables.

Example query names include:

```
qryResultsByFacilityYearAndMedia
qryResultsByChemicalYearAndMedia
qryResultsByYearAndMedia
qryTrendAnnual13
qryTrendStateAndMedia13
```

The SQL definitions of these queries are currently being investigated.

---

### rsei_data1_v2312.accdb

Contains lookup and reference tables:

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

Inspection of the Facility table identified several water-related fields:

```
FinalCOMID
FinalReach
ReachSource
DistanceToReach
WaterReleases
```

These fields associate facilities with National Hydrography Dataset (NHD) flowlines.

Inspection of the Offsite table identified additional wastewater-routing fields:

```
AssignedCOMID
NearCOMID
AssignedReach
NearReach
DistanceToReach
WaterReleases
```

These fields associate off-site wastewater treatment facilities with NHD flowlines.

---

### rsei_data2_v2312.accdb

Contains a single table:

```
Elements
```

The Elements table links directly to Releases through `ReleaseNumber` and stores toxicity-related metrics including:

```
Hazard
Score
Population
CScore
NCScore
```

These values represent toxicity-weighted information associated with each reported release.

---

### rsei_data3_v2312.accdb

Contains:

```
Releases
Submissions
```

The Releases table includes:

```
ReleaseNumber
SubmissionNumber
Media
OffsiteNumber
WaterSequenceNum
```

The Submissions table links releases back to reporting facilities and chemicals.

Inspection of the Media lookup table confirmed the presence of multiple water-related release pathways, including:

- Direct Water Releases
- POTW Transfers
- Off-site Wastewater Treatment
- Wastewater Treatment (excluding POTWs)

---

# Database Relationships

Inspection of the Access databases established the following relational structure:

```
Submissions
      │
      ├── FacilityNumber
      ▼
Facility
      │
      ├── FinalCOMID
      └── FinalReach

Submissions
      │
      ▼
Releases
      │
      ├── ReleaseNumber
      ├── Media
      ├── OffsiteNumber
      └── WaterSequenceNum
              │
              ▼
Elements

Releases
      │
      ▼
Offsite
      │
      ├── AssignedCOMID
      └── NearCOMID
```

These relationships demonstrate that the released Access databases contain substantially more information than the Public Release Data package.

---

# Example Investigation

To verify the relationships between tables, several wastewater releases were manually traced.

For an on-site direct water release:

```
ReleaseNumber = 243123
Media = Direct Water
```

The following relationships were confirmed:

```
Release
    ↓
Submission
    ↓
Facility
    ↓
FinalCOMID = 20357248
```

For an off-site wastewater treatment release:

```
ReleaseNumber = 243133
Media = 762
```

The following relationships were confirmed:

```
Release
    ↓
Offsite Facility
    ↓
NearCOMID = 3398626
WaterSequenceNum = 224551
```

These investigations demonstrate that the published Access databases preserve the linkage between wastewater releases and NHD flowlines through COMID identifiers.

---

# Current Findings

The investigation established that the RSEI Queries databases contain substantially more information than the Public Release Data package.

Specifically, they include:

- facility-level COMID assignments;
- off-site wastewater facility COMID assignments;
- wastewater release classifications;
- release-level identifiers;
- toxicity-weighted release information; and
- relational links between facilities, releases, chemicals, and wastewater routing information.

The investigation also demonstrated that wastewater releases can be traced from reported TRI releases through facilities and off-site wastewater treatment locations to associated NHD COMIDs.

However, despite extensive inspection, the databases do not appear to contain the downstream Water Geographic Microdata tables described in the EPA documentation (e.g., `NHDMicroResults_Onsite` or `NHDMicroResults_Offsite`).

The current working hypothesis is that EPA's published Access queries dynamically reconstruct these downstream flowline results from the relational databases rather than storing them directly within the released datasets.

Accordingly, the next phase of development focuses on reverse engineering the SQL definitions of the Access queries to determine how EPA generates wastewater proximity results.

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
