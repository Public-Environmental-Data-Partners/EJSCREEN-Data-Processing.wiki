# Wastewater Discharge Indicator Development Notes

This page documents the investigation and development of a reproducible workflow for the Wastewater Discharge indicator using the `indicators` branch.

The goal is to determine whether the available RSEI Wastewater Discharge datasets can be used to reproduce the published EJSCREEN indicator and, if successful, develop a reproducible pipeline for future updates.

---

# Background

During development of the updated EJSCREEN indicators, the Wastewater Discharge indicator was identified as a potential proximity-based indicator to investigate.

Unlike the Toxic Releases to Air indicator, which required reconstructing block-group values from RSEI cell-level data, the Wastewater Discharge indicator may rely on different source datasets, spatial processing methods, or aggregation techniques. The first objective is therefore to understand how the published indicator is generated before implementing a reproducible workflow.

---

# Objective

The objectives of this investigation are to:

- Identify the source datasets used to generate the Wastewater Discharge indicator.
- Determine whether the currently available RSEI datasets contain the information required to reproduce the published indicator.
- Develop a prototype workflow for generating updated block-group scores.
- Validate the generated outputs against published EJSCREEN/EJAM values.
- Document the complete workflow and any limitations encountered.

---

# Current Status

**Status:** Initial investigation

Current tasks include:

- Review available RSEI Wastewater Discharge datasets.
- Identify corresponding EJSCREEN documentation.
- Determine the appropriate processing methodology.
- Evaluate whether the workflow can be implemented using existing repository utilities.

---

# Initial Questions

The following questions will guide the investigation:

- Which RSEI datasets are required?
- Are the available datasets compatible with 2020 Census geography?
- Is the published EJSCREEN indicator derived directly from RSEI outputs, or does additional processing occur?
- Does the indicator use proximity calculations similar to Superfund?
- Can the existing proximity pipeline be reused or adapted?

---

# Proposed Workflow

The anticipated workflow is expected to follow a structure similar to:

1. Review source documentation.
2. Acquire raw datasets.
3. Explore and preprocess the data.
4. Develop a prototype processing workflow.
5. Generate Rhode Island outputs.
6. Validate against EJAM.
7. Scale nationally.
8. Document the finalized workflow.

---
