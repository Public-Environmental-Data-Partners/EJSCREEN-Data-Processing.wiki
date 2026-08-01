# Wastewater Discharge Indicator Implementation

This page documents the investigation, development, and implementation of the Wastewater Discharge proximity indicator for the PEDP redevelopment of EPA EJScreen.

Unlike the existing Straw Pipeline pages, which document completed workflows, this page serves as the permanent technical design and implementation reference for the Wastewater Discharge indicator. It is organized by completed implementation stages, so future work can be appended.

---

# Objective

The objective of this work is to reproduce the EJScreen Wastewater Discharge indicator using publicly available source data while adhering to the methodology described in the official EJScreen Technical Documentation.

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
- Block-level scores are population-weighted to produce final block-group scores.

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

Although these datasets provide the core release information used by RSEI, they do not contain downstream Water Geographic Microdata, modelled stream-segment results, or NHD flowline outputs.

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

This database contains only saved Microsoft Access queries, not any data tables.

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

Contains lookup and facility information, including:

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

These fields provide identifiers linking releases to wastewater pathways, but do not contain modelled flowline concentrations.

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

No query performs any spatial processing, hydrologic routing, inverse-distance calculations, or toxicity modelling.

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

Instead, the queries simply summarize results generated by earlier stages of the RSEI modelling process.

---

## Interpretation

The investigation demonstrates that the Microsoft Access databases distributed with the RSEI Queries package are intended for reporting and data exploration rather than reproducing the underlying wastewater modelling workflow.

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
- The Releases table contains `WaterSequenceNum`, indicating that wastewater releases were assigned unique identifiers during the RSEI modelling process.
- The Elements table stores toxicity-weighted quantities and RSEI scores that have already been calculated.
- None of the distributed Microsoft Access queries perform wastewater transport modelling or generate toxicity-weighted concentrations.
- The Water Geographic Microdata described in the EPA documentation are not contained within the publicly distributed RSEI Queries package.
- EPA Water Geographic Microdata containing modelled downstream toxicity-weighted concentrations were identified following further investigation. These datasets provide the modelled flowline results from the RSEI water model and substantially simplify the implementation of the wastewater indicator by eliminating the need to reproduce the hydrologic transport model from first principles.

Taken together, these findings strongly suggest that the Water Geographic Microdata are generated during an earlier internal stage of the RSEI modelling workflow and subsequently used to populate the relational databases distributed through the RSEI Queries package. Consequently, the principal remaining challenge in reproducing the EJScreen Wastewater Discharge indicator is identifying the original Water Geographic Microdata (or an equivalent reproducible source) that links wastewater releases to modelled NHD flowline concentrations.

---

# Water Geographic Microdata Preprocessing

The second major preprocessing workflow constructs a modelled flowline dataset from the EPA Water Geographic Microdata. Unlike the canonical release dataset, which reconstructs facility-level wastewater releases from the public RSEI relational tables, the Water Geographic Microdata represent the outputs of EPA's downstream transport model. Each record corresponds to a modelled concentration along an NHDPlus flowline (identified by COMID) after simulating downstream transport from an individual wastewater release.

Two Water Geographic Microdata datasets are required:

- `NHDMicroResults_conc_aggonsite.zip`
- `NHDMicroResults_conc_aggoffsite.zip`

These datasets contain modelled concentration results for onsite wastewater discharges and offsite wastewater transfers, respectively. Both datasets are processed independently before being combined into a single COMID-level dataset.

Because each compressed archive contains more than 50 million records (over 100 million records combined), the preprocessing workflow was designed to stream the CSV files directly from the compressed ZIP archives without extracting the intermediate files to disk. Streaming avoids the need for approximately 14 GB of temporary storage while allowing the workflow to process the full national datasets using fixed memory.

For each dataset, the preprocessing workflow:

1. streams the CSV directly from the ZIP archive;
2. filters records to the target reporting year;
3. removes records without valid NHDPlus COMIDs;
4. aggregates toxicity-weighted concentration metrics by COMID;
5. summarizes the number of modelled records contributing to each COMID; and
6. performs quality assurance checks on record counts and COMID coverage.

After independent processing, the onsite and offsite datasets are merged into a single COMID-level table. Separate onsite and offsite modelled concentrations are preserved, while combined totals are also calculated for downstream spatial analysis.

The resulting dataset contains one record per NHDPlus COMID together with the modelled toxicity-weighted concentrations required for the wastewater proximity calculations. The dataset is stored in a compressed Apache Parquet file for efficient spatial processing in subsequent pipeline stages.

## Quality Assurance

Several quality assurance checks are performed during preprocessing to verify the integrity of the modelled flowline dataset.

The workflow reports:

- total rows scanned from each EPA archive;
- reporting-year records retained;
- invalid COMID counts;
- unique modelled COMIDs;
- duplicate COMID detection;
- onsite-only, offsite-only, and shared COMID counts; and
- aggregate toxicity-weighted concentration totals.

For the 2021 Water Geographic Microdata, preprocessing produced:

| Metric | Value |
|----------|-------:|
| Onsite rows scanned | 53,481,957 |
| Offsite rows scanned | 53,803,375 |
| Combined modeled COMIDs | 122,168 |
| Duplicate COMIDs | 0 |
| Invalid COMIDs | 0 |

The absence of duplicate COMIDs confirms that the aggregation process successfully produced a single modelled record for each NHDPlus flowline while preserving the cumulative modelled concentrations required for later spatial analysis.

---

# NHDPlus Prototype Validation

Following the identification of the required NHDPlus dataset, a complete prototype workflow was developed to verify that the Water Geographic Microdata could be successfully integrated with the NHDPlus flowline geometry.

The prototype used the reduced Islands NHDPlus geodatabase distributed by EPA. This dataset provides a manageable subset of the national NHDPlus network while preserving the same schema and flowline structure used by the national dataset.

The prototype workflow performed the following steps:

1. downloaded and extracted the NHDPlus Islands geodatabase;
2. identified the `NHDFlowline_Network` layer;
3. validated the available spatial attributes;
4. confirmed that COMID provides a unique identifier for every flowline;
5. joined the COMID-level Water Geographic Microdata with the NHDPlus flowline geometry; and
6. produced a modelled spatial flowline dataset for downstream proximity calculations.

## Validation Results

The prototype confirmed that:

- the NHDFlowline_Network layer contains one unique record for every COMID;
- no duplicate COMIDs were present;
- no missing or invalid geometries were identified;
- the dataset uses the EPSG:4269 (NAD83) coordinate reference system;
- Water Geographic Microdata records successfully join to NHDPlus flowlines using COMID; and
- the resulting modelled flowline dataset preserves both the modelled toxicity metrics and the spatial geometry required for the wastewater proximity calculations.

Using the Islands prototype, 300 modelled COMIDs were successfully matched to NHDPlus flowlines. The relatively small number of matches is expected because the Islands dataset represents only a small geographic subset of the national NHDPlus network, while the Water Geographic Microdata contain modelled results for the entire United States.

The successful prototype demonstrates that the production workflow can be implemented by replacing the Islands test dataset with the complete national NHDPlus dataset while preserving the same preprocessing methodology.

---

# Implementation Architecture 

The implementation is organized into a series of independent modules, each responsible for a specific stage of the wastewater indicator workflow.

The current project structure is:

```text
scripts/wastewater/

├── wastewater_config.json
├── wastewater_config.py
├── nhdplus_config.py
├── fetch_nhdplus.py
├── wastewater_preprocess.py
├── wastewater_microdata_preprocess.py
├── wastewater_nhdplus_preprocess.py
├── wastewater_model_flowlines.py
├── wastewater_combine_flowlines.py
├── wastewater_proximity.py
├── wastewater_indicator.py
├── wastewater_national_qa.py
├── run_state_validation.sh
├── readme.md
└── wastewater_source_data.md
```

The responsibilities of the primary modules are:

- `wastewater_nhdplus_preprocess.py`
  - downloads or reads regional NHDPlus datasets;
  - joins `NHDFlowline` geometry with `PlusFlowlineVAA`;
  - validates the COMID relationship;
  - performs quality assurance; and
  - produces regional NHDPlus flowline datasets containing both geometry and routing attributes.

- `wastewater_model_flowlines.py`
  - joins aggregated EPA Water Geographic Microdata to regional NHDPlus flowlines using COMID;
  - combines spatial geometry with modeled toxicity-weighted concentrations;
  - preserves all regional flowlines;
  - performs quality assurance; and
  - produces regional modeled flowline datasets used by the proximity workflow.

- `wastewater_proximity.py`
  - identifies modeled wastewater flowlines within the EJScreen search distance of populated Census blocks;
  - calculates inverse-distance proximity weights;
  - combines proximity weights with modeled toxicity-weighted concentrations;
  - generates Census block wastewater scores; and
  - prepares the intermediate outputs required for block-group aggregation.

The workflow is intentionally modular so that relational preprocessing, EPA microdata preprocessing, and spatial indicator calculations can be developed, validated, and maintained independently. This separation also allows improvements to one stage of the workflow without requiring changes to the remaining components.

Together, `wastewater_preprocess.py` and `wastewater_microdata_preprocess.py` produce the two primary preprocessing products required for the wastewater indicator: 

(1) a canonical wastewater release dataset describing TRI wastewater releases and 

(2) a COMID-level modelled flowline dataset describing EPA's downstream transport results. These datasets form the inputs to the spatial implementation performed by `wastewater_indicator.py`

---

# Pipeline Implementation

---

## Stage 1 — Configuration

The wastewater configuration files define:

- local and remote pipeline paths;
- preprocessing output locations;
- NHDPlus input locations;
- modelled flowline output locations;
- TRI reporting year;
- modelled wastewater media codes;
- hydrologic transport parameters; and
- EJScreen proximity parameters.

The current configuration includes the documented model thresholds:

```text
Maximum downstream distance: 300 km
Maximum downstream travel time: 7 days
Minimum modelled concentration: 1 × 10⁻⁹ mg/L
EJScreen search distance: 10 km
```

These values remain configurable pending further validation against the EPA methodology.

---

## Stage 2 — Overall Workflow

The wastewater indicator is implemented as a sequence of preprocessing and spatial analysis stages.

```text
RSEI Public Release Data
        │
        ▼
Canonical Wastewater Release Dataset
        │
        ▼
EPA Water Geographic Microdata
        │
        ▼
Water Geographic Microdata Preprocessing
        │
        ▼
Aggregated COMID-Level Modelled Flowline Dataset
        │
        ▼
NHDPlus Flowline Geometry
        │
        ▼
Modelled Flowline Dataset
        │
        ▼
Spatial Proximity Calculations
        │
        ▼
Block Group Indicator

```

The preprocessing workflow reconstructs the relational release information from the public RSEI databases, while the EPA Water Geographic Microdata provide the modelled downstream toxicity-weighted concentrations for each affected NHDPlus flowline. These modelled results are then joined to the NHDPlus geometry before performing the EJScreen proximity calculations.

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
Modelled wastewater releases:              915,286
```

Joining the Submissions table allows filtering to a specific TRI reporting year.

For TRI Reporting Year 2022:

```text
2022 modelled wastewater releases:          28,068

Direct Water releases:                     11,149
POTW transfers:                            16,919

Unique facilities:                          6,659
Unique chemicals:                             263
```

These results verify that the release filtering logic successfully reconstructs the complete wastewater release population for a selected reporting year.

---

## Stage 4 — Facility and Offsite Integration

Facility and Offsite attributes are joined to each modelled release in order to determine the appropriate starting location for downstream transport.

Starting COMIDs are assigned using pathway-specific logic.

Direct water releases use:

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

Overall, COMID source usage was:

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

The preprocessing stage produces a single canonical release-level dataset that serves as the interface between relational preprocessing and the EPA Water Geographic Microdata.

Each record represents one modelled wastewater release for a single TRI reporting year.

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

This canonical dataset provides the validated relational representation of modelled wastewater releases and serves as the interface between the public RSEI relational databases and the EPA Water Geographic Microdata preprocessing workflow. Consolidating the relational data into a single analysis-ready dataset eliminates the need for repeated joins during subsequent stages of implementation.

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

This dataset now serves as the canonical relational representation of modelled wastewater releases and provides a validated reference dataset for subsequent integration with the EPA Water Geographic Microdata.

---

### Design Rationale

Producing a canonical release-level dataset separates relational preprocessing from spatial modelling.

Rather than repeatedly querying and joining the original RSEI relational database throughout the wastewater workflow, all required release information is consolidated into a single validated dataset during preprocessing.

This design provides several advantages:

- downstream transport modelling operates from a single source of truth;
- subsequent stages no longer depend on the structure of the original RSEI databases;
- quality assurance can be performed once during preprocessing rather than repeatedly during later stages; and
- future improvements to the preprocessing or proximity algorithms can be implemented independently of the relational data reconstruction.

Accordingly, the canonical release table forms the interface between relational preprocessing and all subsequent spatial components of the wastewater indicator.

---

## Stage 6 — Discovery of the EPA Water Geographic Microdata

Completion of the canonical wastewater release dataset confirmed that the public RSEI relational databases contained sufficient information to reconstruct the wastewater release inventory, but did not contain the modelled downstream concentrations required by the EJScreen Wastewater Discharge indicator.

Further investigation, together with discussions with the project advisors, identified the EPA Water Geographic Microdata referenced throughout the RSEI documentation. These datasets contain the modelled downstream toxicity-weighted concentrations produced by EPA's hydrologic transport model for every affected NHDPlus flowline.

Two national datasets are required:

- **NHDMicroResults_conc_aggonsite**, containing modelled downstream concentrations for direct water releases; and
- **NHDMicroResults_conc_aggoffsite**, containing modelled downstream concentrations for publicly owned treatment works (POTW) transfers.

The discovery of these datasets fundamentally changed the implementation strategy.

Rather than reproducing EPA's proprietary hydrologic transport model from the wastewater release inventory, the workflow can instead begin from the publicly available modelled flowline outputs generated by the RSEI model. Consequently, subsequent development focuses on preprocessing, validating, and spatially integrating these modelled concentrations with the NHDPlus hydrography used by EJScreen.

---

## Stage 7 — Implementation of Water Geographic Microdata Preprocessing

A dedicated preprocessing workflow (`wastewater_microdata_preprocess.py`) was implemented to transform the EPA Water Geographic Microdata into an analysis-ready modelled flowline dataset suitable for downstream spatial processing.

The preprocessing workflow:

- streams the onsite and offsite datasets directly from their compressed ZIP archives without full extraction;
- filters records to the selected reporting year;
- removes records without valid NHDPlus COMIDs;
- aggregates modelled toxicity-weighted concentrations by COMID;
- combines onsite and offsite modelled concentrations into a unified COMID-level dataset;
- performs comprehensive quality assurance checks; and
- writes the results as a compressed Apache Parquet dataset.

Streaming the compressed archives allows more than 100 million modelled records to be processed using fixed memory while avoiding approximately 14 GB of intermediate extracted CSV files.

The completed preprocessing workflow produces two outputs:

- a canonical COMID-level modelled flowline dataset (`water_microdata_2021_by_comid.parquet`); and
- a quality assurance report documenting record counts, COMID coverage, duplicate detection, and aggregate modelled concentrations.

These outputs form the interface between the EPA Water Geographic Microdata and the spatial implementation of the wastewater indicator.

> **Implementation Note (July 31st, 2026):**
> Initial development preserved onsite, offsite, and combined modeled concentrations for flexibility during validation. Subsequent comparison against the historical EJAM wastewater indicator demonstrated that the published EJAM methodology is best reproduced using the modeled offsite concentrations (`offsite_toxconc`). The production wastewater indicator therefore uses the offsite concentration field for all proximity calculations, while the remaining concentration fields are retained within the intermediate datasets for future investigation.

---

## Implementation Findings

Implementation of the preprocessing stage demonstrated several important characteristics of the public RSEI relational databases.

- The public RSEI databases contain sufficient information to reconstruct the wastewater release inventory used by the indicator.
- Facility and Offsite tables provide NHD identifiers for more than 99% of modelled releases.
- Public relational tables contain all chemical, hazard, and reporting information required to build the release-level dataset.
- The EPA Water Geographic Microdata are distributed as compressed CSV archives that can be streamed directly without extraction, enabling preprocessing of very large datasets while minimizing disk usage.

The investigation initially suggested that reproducing the downstream hydrologic transport model would be the primary challenge. Subsequent identification of the EPA Water Geographic Microdata fundamentally changed the implementation strategy by providing the modelled downstream flowline concentrations directly. The remaining work, therefore, focuses on preprocessing these modelled outputs, integrating them with NHDPlus geometry, and implementing the EJScreen spatial proximity calculations.

---

## Stage 8 — Regional NHDPlus Investigation and Validation

Following preprocessing of the EPA Water Geographic Microdata, the next objective was to identify an appropriate source of NHDPlus flowline geometry for constructing the modelled spatial flowline dataset required by the wastewater proximity calculations. Because the Islands prototype relied on a simplified dataset, an additional investigation was required to determine how the full regional NHDPlus datasets are organized and how they could be integrated into the production workflow.

The initial implementation strategy considered using the national seamless NHDPlus geodatabase. However, because the national archive exceeds 7 GB and requires substantial temporary storage during processing, an investigation was conducted to determine whether the regional NHDPlus distributions contained sufficient information to reconstruct the required flowline geometry.

### Investigation

The publicly available NHDPlus Version 2.1 datasets distributed through the EPA Data Commons were investigated.

Initial exploration identified both:

- the national seamless NHDPlus geodatabase; and
- regional Vector Processing Unit (VPU) datasets.

To evaluate the regional workflow, the Northeast VPU (VPU 01) datasets were downloaded and inspected.

The investigation focused on two regional products:

- **NHDSnapshotFGDB**, containing the NHD flowline geometry; and
- **NHDPlusAttributes**, containing routing and hydrologic attribute tables.

Inspection of the geodatabase confirmed that the regional flowline geometry is stored within the `NHDFlowline` layer. Unlike the Islands prototype, the regional geodatabase does not contain an `NHDFlowline_Network` layer.

The corresponding `PlusFlowlineVAA` attribute table was then examined to determine how the routing attributes relate to the flowline geometry.

### Validation

Inspection of the regional datasets demonstrated that the flowline geometry and routing attributes are distributed separately. Unlike the Islands prototype, which exposes a dedicated `NHDFlowline_Network` layer containing COMIDs directly, the regional datasets distribute the flowline geometry and routing attributes across separate products. Consequently, identifying the relationship between these datasets became the primary objective of the validation stage.

The `NHDFlowline` layer contains the flowline geometry together with the `Permanent_Identifier` field, while the `PlusFlowlineVAA` table contains the corresponding NHDPlus routing attributes indexed by `ComID`.

A complete validation was performed by joining `NHDFlowline` with `PlusFlowlineVAA` using the candidate identifier relationship between `Permanent_Identifier` and `ComID`. Additional quality assurance compared `ReachCode`, `FCode`, and `LengthKM` across the joined records to verify that the relationship was correct.

The validation confirmed that:

- `Permanent_Identifier` and `ComID` form a one-to-one correspondence;
- all matched records contain identical `ReachCode` values;
- all matched records contain identical `FCode` values;
- all matched records contain identical `LengthKM` values; and
- the joined dataset preserves one unique record for every matched flowline.

Validation statistics for the Northeast prototype were:

| Metric | Value |
|----------|-------:|
| NHDFlowline records | 68,837 |
| PlusFlowlineVAA records | 67,906 |
| Successfully matched flowlines | 67,906 |
| Duplicate join identifiers | 0 |
| ReachCode agreement | 100% |
| FCode agreement | 100% |
| Length agreement | 100% |
| Geometry-only flowlines | 931 |

The remaining 931 flowlines contained geometry but no corresponding NHDPlus routing attributes. Because the EPA Water Geographic Microdata are indexed by COMID, these unmatched flowlines are not expected to participate in the wastewater proximity calculations.

### Implementation Implications

The investigation establishes that the regional NHDPlus datasets contain all information required to construct the modelled flowline geometry used by the wastewater indicator.

Rather than downloading the national seamless geodatabase, the production workflow can process each regional VPU independently by:

1. reading the `NHDFlowline` geometry;
2. reading the corresponding `PlusFlowlineVAA` routing attributes;
3. joining both datasets using:

```text
Permanent_Identifier == ComID
```

4. joining the EPA Water Geographic Microdata using COMID; and
5. writing a regional modelled flowline dataset for subsequent national aggregation.

This approach substantially reduces storage requirements while remaining fully consistent with the structure of the publicly distributed NHDPlus Version 2.1 datasets.

---

## Stage 9 — Regional Modeled Flowline Construction

Following validation of the regional NHDPlus preprocessing workflow, the aggregated EPA Water Geographic Microdata were joined to the regional NHDPlus flowlines to construct the modeled spatial flowline dataset required for the EJScreen wastewater indicator.

Unlike the earlier Islands prototype, which demonstrated only the feasibility of joining modeled concentrations to NHDPlus geometry, this implementation establishes the production workflow for regional processing.

The workflow performs the following steps:

1. reads the regional NHDPlus flowline dataset produced by `wastewater_nhdplus_preprocess.py`;
2. reads the aggregated COMID-level Water Geographic Microdata;
3. joins modeled concentrations to NHDPlus flowlines using COMID;
4. preserves all NHDPlus flowlines regardless of whether modeled concentrations are present;
5. assigns zero concentrations to unmatched flowlines; and
6. performs quality assurance before writing the modeled regional flowline dataset.

### Validation Results

The Northeast prototype (VPU 01) produced the following quality assurance results:

| Metric | Value |
|----------|-------:|
| Total flowlines | 68,837 |
| Flowlines matched to Water Geographic Microdata | 2,716 |
| Positive modeled concentrations | 2,590 |
| Zero modeled concentrations | 66,247 |
| Duplicate COMIDs | 0 |
| Negative concentrations | 0 |

The completed modeled flowline dataset contains both the NHDPlus geometry and the modeled toxicity-weighted concentrations generated by EPA's RSEI water model. This dataset serves as the direct spatial input to the wastewater proximity calculations described in the EJScreen Technical Documentation.

### Implementation Findings

Review of both the RSEI Geographic Microdata documentation and the EJScreen Technical Documentation demonstrated that the EPA Water Geographic Microdata already represent the outputs of EPA's downstream hydrologic transport model.

Consequently, the production workflow does not reproduce downstream transport. Instead, implementation proceeds directly from the modeled flowline concentrations to the EJScreen proximity calculations.

The remaining implementation therefore focuses exclusively on identifying nearby modeled flowlines, computing inverse-distance proximity weights, and aggregating resulting wastewater exposure scores to Census block groups.

## Stage 10 — Wastewater Proximity Indicator Implementation

Following construction of the modeled regional flowline datasets, the final implementation stage computes the Wastewater Discharge proximity indicator described in the EJScreen Technical Documentation.

Unlike the preceding preprocessing workflows, which prepare the modeled wastewater concentrations and associated NHDPlus flowline geometry, this stage performs the spatial proximity calculations required to estimate wastewater exposure for populated Census block groups.

The implementation follows the methodology described in the official EJScreen Technical Documentation by combining modeled toxicity-weighted concentrations with inverse-distance proximity weighting before aggregating results from Census blocks to Census block groups.

### Implementation

The proximity workflow performs the following steps:

1. reads the modeled regional wastewater flowline dataset;
2. reads the Census block population-weight dataset;
3. projects both datasets to the common projected coordinate reference system (EPSG:5070);
4. identifies Census blocks located within 10 km of modeled wastewater flowlines;
5. computes the Euclidean distance between each targeted Census block and nearby modeled flowlines;
6. converts distances to inverse-distance proximity weights, capped at the EJScreen maximum weight;
7. multiplies each proximity weight by the modeled toxicity-weighted concentration associated with the corresponding flowline;
8. sums contributions from all nearby modeled flowlines to produce Census block wastewater scores;
9. applies Census block population fractions; and
10. aggregates weighted block scores to produce the final Census block-group wastewater indicator.

To improve computational efficiency, the implementation uses GeoPandas spatial indexing to identify candidate flowlines prior to calculating exact geometric distances. This substantially reduces the number of distance calculations required while preserving the exact EJScreen search distance methodology.

### Validation Results

The completed workflow was validated using the Northeast regional dataset (VPU 01) and the State of Rhode Island.

Quality assurance produced the following results:

| Metric | Value |
|----------|-------:|
| Regional VPU | 01 |
| Validation State | Rhode Island |
| Total modeled flowlines | 68,837 |
| Positive modeled flowlines | 2,590 |
| Census blocks | 25,649 |
| Targeted Census blocks | 21,008 |
| Block-flowline pairs | 513,516 |
| Final Census block groups | 792 |

The resulting wastewater indicator produced:

| Statistic | Value |
|------------|------:|
| Minimum score | 0.0000 |
| Maximum score | 122.8989 |
| Mean score | 7.3235 |
| Positive block groups | 708 |
| Zero-valued block groups | 84 |

Additional validation confirmed that:

- every Rhode Island Census block group was represented exactly once in the final output;
- no duplicate Census block groups were generated;
- no missing Census block groups were identified;
- all calculated scores were finite and non-negative; and
- the complete workflow executed successfully without geometry, projection, or aggregation errors.

These validation results demonstrate that the implemented workflow successfully reproduces the complete spatial methodology required for the Wastewater Discharge indicator and provides the final Census block-group wastewater scores required by the PEDP redevelopment of EJScreen.

### Implementation Findings

Implementation of the wastewater proximity workflow confirmed that the EPA Water Geographic Microdata provide all modeled toxicity-weighted concentration information required for the EJScreen indicator.

Consequently, the production workflow does not reproduce EPA's downstream hydrologic transport model. Instead, the implementation begins from the publicly available modeled flowline concentrations and performs the spatial proximity calculations described in the EJScreen Technical Documentation.

Completion of this stage established the first fully operational implementation of the Wastewater Discharge indicator within the PEDP pipeline framework. Subsequent development generalized the workflow for national execution, completed successful processing for all forty-nine CONUS jurisdictions, and validated the resulting indicator against the historical EJAM wastewater reference implementation.

---

## Stage 11 — National NHDPlus Pipeline Refactoring

Following successful validation of the regional wastewater proximity workflow, the implementation was refactored to support execution across all conterminous United States NHDPlus Vector Processing Units (VPUs).

The original prototype was developed using a single regional dataset (VPU 01) to validate the methodology. Production implementation required generalizing the workflow so that identical processing could be applied to every regional NHDPlus distribution while maintaining a consistent interface with the shared PEDP pipeline framework.

### Configuration Refactoring

A centralized configuration module (`nhdplus_config.py`) was implemented to define the supported regional VPUs together with their corresponding EPA download locations.

This configuration is shared by:

- `fetch_nhdplus.py`
- `wastewater_nhdplus_preprocess.py`
- `wastewater_model_flowlines.py`

Centralizing the VPU definitions eliminates duplicated configuration across scripts and allows future updates to be performed in a single location.

### Multi-VPU Processing

The implementation was expanded from the initial Northeast prototype to support all twenty-one conterminous NHDPlus VPUs.

Each regional workflow now:

1. downloads the required regional NHDPlus datasets;
2. preprocesses regional flowline geometry and routing attributes;
3. joins EPA Water Geographic Microdata by COMID;
4. constructs modeled regional flowline datasets; and
5. performs independent quality assurance.

Processing each VPU independently substantially reduces storage requirements compared to the national seamless NHDPlus geodatabase while preserving compatibility with the publicly distributed NHDPlus Version 2.1 datasets.

### National Processing Results

The generalized workflow was successfully executed across all twenty-one conterminous NHDPlus VPUs.

For each VPU, the implementation completed:

1. regional NHDPlus preprocessing;
2. COMID validation;
3. Water Geographic Microdata integration;
4. modeled flowline construction; and
5. independent quality-assurance reporting.

Quality assurance confirmed successful processing for all regional datasets while preserving a consistent output schema across VPUs.

During implementation, one regional schema inconsistency was identified within VPU 12. The regional `PlusFlowlineVAA` table contained two optional routing attributes (`PathTime` and `TravTime`) that were not present in the remaining VPU datasets. Because these attributes are not required by the wastewater indicator methodology, the preprocessing workflow was updated to remove these optional fields before writing the standardized regional flowline dataset. This ensures that all modeled regional flowline datasets share an identical schema while preserving the schema validation performed during national dataset construction.

Successful execution across all twenty-one VPUs establishes the complete regional preprocessing workflow required for national wastewater indicator generation.

---

## Stage 12 — National Modeled Flowline Construction

Although wastewater processing is performed independently for each regional VPU, the EJScreen proximity methodology requires modeled flowlines to be available continuously across regional boundaries.

To support national execution, a dedicated workflow (`wastewater_combine_flowlines.py`) was implemented.

The workflow:

1. discovers all available regional modeled flowline datasets;
2. retains only flowlines with positive modeled concentrations;
3. validates COMID uniqueness across all processed VPUs;
4. combines the regional datasets into a single national modeled flowline dataset; and
5. writes accompanying quality-assurance metadata.

Restricting the combined dataset to positive modeled concentrations substantially reduces dataset size while preserving all flowlines capable of contributing to wastewater exposure calculations.

### Validation

Following completion of the regional processing workflow, the national modeled flowline construction workflow was executed using all twenty-one conterminous NHDPlus VPUs.

The workflow successfully:

- discovered all modeled regional flowline datasets;
- validated required attributes and coordinate reference systems;
- retained only flowlines with positive modeled concentrations;
- combined all regional datasets into a single national GeoParquet;
- generated accompanying quality-assurance metadata; and
- confirmed consistent schemas across all regional datasets.

National processing produced:

| Metric | Value |
|----------|-------:|
| Processed VPUs | 21 |
| Total positive modeled flowlines | 113,920 |
| Duplicate COMIDs | 0 |
| Output CRS | EPSG:4269 |

The absence of duplicate COMIDs confirms that independently processed regional datasets can be combined into a single national modeled flowline dataset without introducing duplicate modeled stream segments.

---

## Stage 13 — Generalization of the Proximity Workflow

The wastewater proximity implementation was subsequently generalized to support both regional and national modeled flowline datasets without modifying the underlying spatial methodology.

Rather than requiring a regional VPU dataset as input, the workflow now accepts either:

- a regional modeled flowline dataset generated from a single VPU; or
- a combined national modeled flowline dataset produced by `wastewater_combine_flowlines.py`.

This refactoring allows the same proximity implementation to be used during both regional development and national production execution.

### Validation

The generalized workflow was validated by comparing two independent executions for the State of New Jersey:

1. the original VPU 02 modeled flowline dataset; and
2. the combined modeled flowline dataset containing VPUs 01 and 02.

Both executions produced identical wastewater indicator results.

| Metric | Regional Dataset | Combined Dataset |
|----------|----------------:|-----------------:|
| Targeted Census blocks | 81,340 | 81,340 |
| Block-flowline pairs | 1,644,983 | 1,644,983 |
| Final Census block groups | 6,599 | 6,599 |

These identical outputs demonstrate that the generalized implementation preserves the regional methodology while enabling national execution. Flowlines outside the analysis region do not affect the resulting indicator because only flowlines located within the EJScreen search distance contribute to the proximity calculation.

---

## Stage 14 — National Workflow Orchestration

Following completion of the regional and national preprocessing workflows, a dedicated orchestration script (`wastewater_indicator.py`) was implemented to automate execution of the wastewater indicator pipeline.

The orchestrator provides a single entry point for indicator generation while coordinating the national modeled flowline construction and state-level proximity calculations.

### Implementation

The orchestrator:

1. reads local or remote pipeline configuration;
2. validates requested processing states;
3. verifies the existence of the national modeled flowline dataset;
4. rebuilds the national dataset when required;
5. executes the wastewater proximity workflow for each requested state;
6. verifies that all expected outputs were successfully generated; and
7. reports processing status for each state.

The implementation supports overwrite control, automatic skipping of completed outputs, and execution of individual states or complete national processing using a common command-line interface.

### Rhode Island Validation

End-to-end validation was performed using Rhode Island.

The complete workflow successfully:

- constructed the national modeled flowline dataset;
- loaded 113,920 modeled positive-concentration flowlines;
- processed 25,649 Census blocks;
- identified 21,008 targeted Census blocks;
- generated 513,516 block-flowline pairs;
- aggregated results to 792 Census block groups; and
- produced all expected indicator and quality-assurance outputs.

These validation results confirm successful integration of the national preprocessing workflow with the wastewater proximity implementation.

### National Execution

Following successful Rhode Island validation, the complete wastewater indicator workflow was executed nationally using the workflow orchestrator.

The orchestrator automatically:

1. verified the national modeled flowline dataset;
2. skipped completed preprocessing products when appropriate;
3. executed wastewater proximity calculations independently for every supported CONUS state;
4. verified the expected outputs for each state; and
5. generated accompanying quality-assurance reports.

National execution completed successfully for all forty-eight conterminous states together with the District of Columbia.

The completed workflow generated:

| Metric | Value |
|----------|-------:|
| Jurisdictions processed | 49 |
| Final block-group datasets | 49 |
| QA reports generated | 49 |

Verification confirmed that every processed jurisdiction produced the complete set of expected outputs, including:

- targeted Census blocks;
- block-flowline contribution tables;
- final Census block-group indicator values; and
- workflow quality-assurance summaries.

Successful completion of the national workflow demonstrates that the implementation scales from regional development datasets to complete national production processing while maintaining consistent outputs across all supported jurisdictions.

### National Quality Assurance

Following national execution, an additional quality-assurance workflow (`wastewater_national_qa.py`) was implemented to summarize the completed indicator outputs across all processed jurisdictions.

The workflow automatically computes summary statistics for every state together with national aggregate statistics, including:

- Census block-group counts;
- minimum, maximum, mean, and median wastewater scores;
- zero-valued indicators;
- missing values; and
- state-level summary rankings.

National quality assurance produced the following results:

| Metric | Value |
|----------|-------:|
| Jurisdictions processed | 49 |
| Total Census block groups | 238,193 |
| Missing values | 0 |
| Zero-valued block groups | 88,559 |
| National minimum | 0.0000 |
| National maximum | 1,119,829.8959 |
| National mean | 195.7825 |
| National median | 0.0117 |

The quality-assurance summary confirmed that every supported jurisdiction completed successfully, no missing indicator values were produced, and the resulting indicator distribution is consistent with the highly skewed distribution expected for a proximity-based environmental exposure indicator.

Additional investigation of unusually large wastewater scores confirmed that the highest indicator values originate from localized wastewater discharge hotspots present within the EPA Water Geographic Microdata rather than from duplicate joins, population-weighting errors, or aggregation issues. Independent reconstruction of several high-scoring block groups reproduced the final indicator values exactly, providing additional confidence that the implemented workflow correctly follows the intended proximity methodology.

---

## Stage 15 — EJAM Validation

Following completion of the national implementation, the wastewater indicator was validated against the historical EJAM Wastewater Discharge indicator.

### Initial Investigation

Validation initially used the combined modeled concentration field

```
total_toxconc
```

and compared the resulting indicator against the EJAM field

```
proximity.npdes
```

Although every Census block group matched successfully, the resulting agreement was poor.

Subsequent investigation of several Rhode Island hotspot locations demonstrated that the disagreement originated from the modeled concentration input rather than from the spatial proximity implementation. Population weighting, inverse-distance calculations, and block-group aggregation were independently reproduced and confirmed to be correct.

### Offsite Concentration Validation

Additional testing demonstrated that using only the modeled offsite wastewater concentrations

```
offsite_toxconc
```

produced substantially stronger agreement with EJAM than either the combined or onsite concentrations.

The modeled flowline combination workflow was therefore updated so that the wastewater indicator uses only the offsite modeled concentrations during proximity calculations.

### Rhode Island Validation Results

Validation against EJAM produced:

| Metric | Value |
|----------|-------:|
| Matched block groups | 792 |
| Missing EJAM values | 7 |
| Missing pipeline values | 0 |
| Pearson correlation | 0.951 |
| Spearman correlation | 0.933 |

The strong correlation confirms that the updated implementation successfully reproduces the spatial behavior of the historical EJAM wastewater indicator.

Although absolute indicator values remain on different numeric scales, the resulting agreement demonstrates that the implemented methodology reproduces the expected spatial ranking of wastewater exposure across Census block groups.

This validation establishes the first successful comparison between the PEDP wastewater implementation and the historical EJAM wastewater indicator.

---

## Current Status

The wastewater indicator implementation now includes:

- preprocessing of EPA Water Geographic Microdata;
- preprocessing of all twenty-one regional NHDPlus datasets;
- construction of modeled regional flowline datasets;
- national modeled flowline generation;
- generalized state-level proximity calculations;
- automated national workflow orchestration;
- successful execution for all 49 CONUS jurisdictions;
- national quality-assurance reporting;
- validation against the historical EJAM wastewater indicator; and
- comprehensive project documentation.

The implementation is now functionally complete. Future work will primarily consist of updating the indicator for newer EPA release years, incorporating future methodological refinements if additional EPA documentation becomes available, and integrating the completed workflow into the broader PEDP production pipeline.