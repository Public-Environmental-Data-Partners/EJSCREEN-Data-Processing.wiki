# Wastewater Discharge Proximity Workflow (Development)

This page documents the investigation, development, and implementation of the Wastewater Discharge proximity indicator for the PEDP redevelopment of EPA EJScreen.

Unlike the existing Straw Pipeline pages, which document completed workflows, this page serves as the permanent technical design and implementation reference for the Wastewater Discharge indicator. It is organized by completed implementation stages so future work can be appended rather than rewriting previous sections.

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

However, the actual flowline-level modelling results referenced throughout the EPA documentation—including the Water Geographic Microdata datasets (`NHDMicroResults_Onsite` and `NHDMicroResults_Offsite`)—are not present within the distributed databases.

The saved Access queries, therefore, operate exclusively on previously computed outputs and provide no information regarding how the Water Geographic Microdata were originally generated.

---

# Investigation Findings

The investigation now establishes the following:

- The public RSEI relational databases contain facility, release, chemical, and toxicity information required to summarize wastewater releases.
- The databases include identifiers linking facilities and off-site wastewater destinations to NHD flowlines (e.g., `FinalCOMID`, `AssignedCOMID`, and `NearCOMID`).
- The Releases table contains `WaterSequenceNum`, indicating that wastewater releases were assigned unique identifiers during the RSEI modeling process.
- The Elements table stores toxicity-weighted quantities and RSEI scores that have already been calculated.
- None of the distributed Microsoft Access queries perform wastewater transport modeling or generate toxicity-weighted concentrations.
- The Water Geographic Microdata described in the EPA documentation are not contained within the publicly distributed RSEI Queries package.

Taken together, these findings strongly suggest that the Water Geographic Microdata are generated during an earlier internal stage of the RSEI modelling workflow and subsequently used to populate the relational databases distributed through the RSEI Queries package. Consequently, the principal remaining challenge in reproducing the EJScreen Wastewater Discharge indicator is identifying the original Water Geographic Microdata (or an equivalent reproducible source) that links wastewater releases to modelled NHD flowline concentrations.

---

# Implementation Architecture 

Development of the wastewater indicator has begun using the existing PEDP Superfund proximity pipeline as an architectural reference.

The initial implementation is divided into three distinct stages:

```text
RSEI relational preprocessing
        ↓
NHD downstream transport and concentration modeling
        ↓
EJScreen proximity scoring and block-group aggregation
```

The corresponding development files are:

```text
scripts/wastewater/

├── wastewater_config.json
├── wastewater_config.py
├── wastewater_preprocess.py
├── wastewater_transport.py
├── wastewater_indicator.py
├── run_state_validation.sh
├── readme.md
└── wastewater_source_data.md
```

The responsibilities of the primary modules are currently defined as follows:

- `wastewater_preprocess.py`
  - reads the relevant RSEI relational tables;
  - identifies modeled direct-water releases and transfers to publicly owned treatment works;
  - links releases to submissions, chemicals, facilities, off-site destinations, and RSEI result fields;
  - assigns the appropriate starting NHD COMID; and
  - writes a canonical release-level input dataset.

- `wastewater_transport.py`
  - will read the preprocessed release records and an NHDPlus stream network;
  - trace each modeled release downstream from its starting COMID;
  - apply the documented dilution, travel-time, and chemical-decay methodology;
  - calculate concentration and toxicity-weighted concentration by downstream flowline; and
  - write a canonical modeled-flowline dataset.

- `wastewater_indicator.py`
  - will use the modeled toxicity-weighted flowline results;
  - identify stream segments within 10 km of Census block centroids;
  - apply the documented inverse-distance proximity calculation;
  - calculate block-level wastewater scores; and
  - population-weight the block results to Census block groups.

The configuration currently records the primary documented model thresholds:

```text
Maximum downstream distance: 300 km
Maximum downstream travel time: 7 days
Minimum modeled concentration: 1 × 10⁻⁹ mg/L
EJScreen proximity search distance: 10 km
```

These values remain configurable and will be verified against the RSEI and EJScreen technical documentation throughout implementation.

---

# Pipeline Implementation

---

## Stage 1 — Configuration

The wastewater configuration files define:

- local and remote pipeline paths;
- preprocessing output locations;
- NHDPlus input locations;
- modeled flowline output locations;
- TRI reporting year;
- modeled wastewater media codes;
- hydrologic transport parameters; and
- EJScreen proximity parameters.

The current configuration includes the documented model thresholds:

```text
Maximum downstream distance: 300 km
Maximum downstream travel time: 7 days
Minimum modeled concentration: 1 × 10⁻⁹ mg/L
EJScreen search distance: 10 km
```

These values remain configurable pending further validation against the EPA methodology.

---

## Stage 2 — Preprocessing Workflow

The preprocessing workflow reconstructs the complete wastewater release inventory by progressively enriching the public RSEI relational tables. Rather than repeatedly joining tables during downstream modelling, all required release information is consolidated into a single canonical dataset.

The implemented preprocessing sequence is:

```text
RSEI Releases
        │
        ▼
Filter Water Media
        │
        ▼
Join Submissions
        │
        ▼
Filter TRI Year
        │
        ▼
Join Facility
        │
        ▼
Join Offsite
        │
        ▼
Assign Starting COMID
        │
        ▼
Join Chemical
        │
        ▼
Join Media
        │
        ▼
Join Elements
        │
        ▼
Canonical Wastewater Release Table
```

The implemented pathway filtering currently includes:

```text
Media 3
Direct Water Releases

Media 6
Transfers to Publicly Owned Treatment Works (POTWs)
```

---

## Stage 3 — Release Filtering

The preprocessing workflow first reads the complete RSEI Releases table before restricting the data to modeled wastewater pathways.

Validation of the exported Release table produced:

```text
Total Releases records:                 7,779,858
Modeled wastewater releases:              915,286
```

Joining the Submissions table allows filtering to a specific TRI reporting year.

For TRI Reporting Year 2022:

```text
2022 modeled wastewater releases:          28,068

Direct Water releases:                     11,149
POTW transfers:                            16,919

Unique facilities:                          6,659
Unique chemicals:                             263
```

These results verify that the release filtering logic successfully reconstructs the complete wastewater release population for a selected reporting year.

---

## Stage 4 — Facility and Offsite Integration

Facility and Offsite attributes are joined to each modeled release in order to determine the appropriate starting location for downstream transport.

Starting COMIDs are assigned using pathway-specific logic.

Direct-water releases use:

```text
Facility.FinalCOMID
```

POTW transfers use:

```text
Offsite.AssignedCOMID

fallback →

Offsite.NearCOMID
```

Validation of COMID assignment produced:

| Pathway | Releases | COMID Coverage |
|----------|---------:|---------------:|
| Direct Water | 11,149 | 99.17% |
| POTW Transfer | 16,919 | 99.74% |

Overall COMID source usage was:

```text
Facility.FinalCOMID          11,057

Offsite.AssignedCOMID         7,583

Offsite.NearCOMID             9,292

Missing                         136
```

The remaining missing records will be investigated during quality assurance to determine whether they reflect missing NHD mappings, incomplete source data, or expected edge cases.

---

## Stage 5 — Canonical Release Table

The final preprocessing stage enriches each modelled wastewater release using the remaining RSEI relational tables.

These tables provide the descriptive metadata and toxicity metrics required for downstream hydrologic modelling and indicator calculation.

Specifically, the preprocessing joins:

- **Chemical**, which provides chemical identifiers, names, and CAS information;
- **Media**, which provides standardized release pathway descriptions; and
- **Elements**, which provides the toxicity-weighted release quantities and RSEI hazard metrics calculated by the RSEI model.

The resulting canonical wastewater release table contains:

- release identifiers;
- submission information;
- TRI reporting year;
- wastewater pathway;
- release quantities;
- toxicity-weighted quantities;
- RSEI hazard metrics;
- chemical metadata;
- media metadata;
- facility information;
- offsite information;
- starting COMID;
- starting reach; and
- QA flags documenting data completeness.

### Canonical Release Table Schema

The preprocessing stage produces a single canonical release-level dataset that serves as the interface between relational preprocessing and downstream hydrologic transport.

Each record represents one modeled wastewater release for a single TRI reporting year.

The dataset consolidates information that is distributed across multiple RSEI relational tables into a single analysis-ready table containing:

- release identifiers;
- reporting metadata;
- chemical metadata;
- media metadata;
- release quantities;
- toxicity-weighted quantities;
- RSEI hazard metrics;
- facility information;
- off-site wastewater information;
- assigned starting COMID;
- assigned starting reach; and
- quality-assurance flags documenting record completeness.

This canonical dataset provides the sole relational input to the downstream transport model, eliminating the need for additional joins during subsequent stages of the wastewater indicator workflow.

The completed release table is written to:

```text
scripts/wastewater/pipeline/preprocessed_input/releases/
wastewater_releases.csv
```

Validation of the canonical release table produced:

```text
Rows written:                     28,068

Chemical coverage:               100%

Media coverage:                  100%

Elements coverage:               100%

Duplicate ReleaseNumber values:    0
```

This dataset now serves as the canonical input to the downstream hydrologic transport model.

---

### Design Rationale

Producing a canonical release-level dataset separates relational preprocessing from spatial modeling.

Rather than repeatedly querying and joining the original RSEI relational database throughout the wastewater workflow, all required release information is consolidated into a single validated dataset during preprocessing.

This design provides several advantages:

- downstream transport modeling operates from a single source of truth;
- subsequent stages no longer depend on the structure of the original RSEI databases;
- quality assurance can be performed once during preprocessing rather than repeatedly during later stages; and
- future improvements to the transport or proximity algorithms can be implemented independently of the relational data reconstruction.

Accordingly, the canonical release table forms the interface between relational preprocessing and all subsequent spatial components of the wastewater indicator.

---

## Implementation Findings

Implementation of the preprocessing stage demonstrated several important characteristics of the public RSEI relational databases.

- The public RSEI databases contain sufficient information to reconstruct the wastewater release inventory used by the indicator.
- Facility and Offsite tables provide NHD identifiers for more than 99% of modeled releases.
- Public relational tables contain all chemical, hazard, and reporting information required to build the release-level dataset.
- The principal missing component remains the downstream transport model that converts release points into modeled toxicity-weighted concentrations along NHD flowlines.

These findings substantially reduce uncertainty regarding the feasibility of reproducing the wastewater indicator using publicly available data.

---

## Future Implementation Stages

The remaining implementation work consists of two major computational stages.

### Hydrologic Transport

This stage will:

- construct the NHD flowline network;
- trace each release downstream from its starting COMID;
- implement the RSEI transport methodology;
- compute toxicity-weighted concentrations along flowlines; and
- generate a modeled flowline dataset.

### EJScreen Proximity Model

The final stage will:

- identify modeled flowlines within 10 km of Census block centroids;
- apply the documented inverse-distance weighting;
- calculate Census block wastewater scores; and
- aggregate results to Census block groups using population weighting.