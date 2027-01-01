# Python Environment — UA-Puma

## Initial target

- Python 3.11.
- One unified environment for data preparation, surrogate training/inference, calibration, diagnostics, and visualization.
- UA-Puma only for the initial extraction.
- Follow the current UArizona HPC micromamba instructions and the repository's accepted Puma profile conventions.

## Preparation status

The environment YAML is intentionally not finalized yet. First audit imports and runtime dependencies in the accepted extraction baseline, including NetCDF/HDF5 libraries, scikit-learn, MCMC dependencies, plotting, and legacy pickle compatibility.

The user will create the environment on UA-Puma with assistance. Before extraction begins, an agent must validate package imports and versions from a compute-node allocation, not from a login-node Python session.

## Planned environment deliverables

- Unified environment YAML.
- Any pip-only dependency list, if needed.
- Installation instructions aligned with UA-Puma documentation.
- A small environment verification command/script.

Do not copy the existing OLMT environment wholesale: it includes dependencies unrelated to this repository. Do not add PyTorch/GPU dependencies as part of the extraction baseline; performance work is a later, separate effort.
