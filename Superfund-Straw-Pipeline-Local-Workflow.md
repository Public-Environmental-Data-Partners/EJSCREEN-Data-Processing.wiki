# Superfund Straw Pipeline Local Workflow

This page documents the local workflow for running and validating the Superfund indicator pipeline using the `indicators` branch.

---

# Objective

The goal of this workflow is to reproduce the EJSCREEN Superfund indicator using the existing local pipeline structure. This page documents the required setup, input data, commands, outputs, validation steps, and troubleshooting notes.

---

# Workflow Overview

1. Review the Superfund pipeline scripts and configuration files.
2. Fetch or locate the required raw Superfund source data.
3. Run preprocessing to standardize the input data.
4. Generate per-state indicator outputs.
5. Concatenate state outputs into a national dataset, if applicable.
6. Validate generated outputs against EJSCREEN / EJAM reference values.
7. Document any errors, fixes, or data limitations.

---

# Repository Location

```text
scripts/superfund/