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
2. Determine whether EPA publishes the required NHD flowline data.
3. Understand how toxicity values are attached to stream segments.
4. Design preprocessing steps compatible with the shared pipeline framework.
5. Implement a reproducible proximity workflow.
6. Validate generated scores against EJAM.

---

# Data Investigation

## Expected Inputs

The published methodology suggests the workflow requires:

- RSEI wastewater toxicity results
- National Hydrography Dataset (NHD) flowlines
- Census 2020 block groups
- Census 2020 population-weighted block centroids
- Shared state configuration metadata

Additional supporting datasets may be required depending on how EPA distributes the RSEI wastewater products.

---

# Repository Investigation

This section documents how the existing PEDP repository was searched for reusable components and previous development work.

(To be completed.)

---

# Workflow Design

This section documents the final computational workflow once the required datasets and methodology have been confirmed.

(To be completed.)

---

# Validation

This section will document comparison against EJAM outputs, summary statistics, maps, and validation results.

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
