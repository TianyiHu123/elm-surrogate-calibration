# Accepted Architecture Decisions

This document records accepted decisions from the Session 2 architecture discussion. It is not the detailed extraction specification.

| ID | Decision |
|---|---|
| D01 | Surrogate and calibration code is extracted into this independent repository; it must not require an OLMT checkout at runtime. |
| D02 | The old implementation remains unchanged on its existing OLMT feature branch for historical reference. No removal or cleanup of that code is part of extraction. |
| D03 | Initial scope is current three-stage training/development/inference and PPE1/PPE2 calibration. GSA and older standalone training workflows are excluded. |
| D04 | Supported scientific families are Native PPE1, Native PPE2, and fixed-EFC PPE2. |
| D05 | Initial supported domain is the current nine NEON sites and registered 18-parameter schema. Additional sites/schemas are future work. |
| D06 | Legacy ELM case pickles are read through an isolated compatibility adapter. Do not write modified ELM case pickles. |
| D07 | Normalize legacy pickle contents into a clean internal representation; downstream scientific code must not depend on the legacy ELMcase object model. |
| D08 | A future portable OLMT-exported snapshot interface may replace/supplement direct pickle compatibility; not part of initial extraction. |
| D09 | Preserve existing trained-surrogate artifact serialization and loading contracts initially. |
| D10 | A complete surrogate release is one immutable full-chain product containing spinup, GPP, and SR stages and required scientific metadata. |
| D11 | Calibration explicitly references immutable upstream surrogate, observation, prior, and parameter-schema identities. Never select scientific inputs implicitly as latest. |
| D12 | Use one task-oriented experiment configuration consumed by separate operation-specific drivers. |
| D13 | Input/output paths are specified directly in each task configuration; no mandatory HPC path mapping layer. |
| D14 | Parameter definitions, order, bounds, transforms, and constraints live in registered, versioned scientific schemas. |
| D15 | Remove case/site/campaign-specific assumptions from reusable implementation; select experiment-specific values through validated configuration or explicit CLI arguments. |
| D16 | The repository owns ELM-output ingestion and three-stage training-data preparation, following the established three-stage pipeline. |
| D17 | Raw NEON observation extraction/processing remains outside; calibration-specific observation loading and operators belong here. |
| D18 | Preserve the existing OLMT-consumable parameter text/NetCDF export interface. |
| D19 | Scientific behavior is the extraction baseline. Do not combine extraction with model, likelihood, prior, uncertainty, or performance redesign. |
| D20 | Numerical equivalence uses defensible existing tolerances and exact identity/schema checks where appropriate; universal bitwise identity is not required. |
| D21 | Existing Native PPE1, Native PPE2, and fixed-EFC PPE2 releases remain loadable without retraining or format conversion. |
| D22 | Full extraction validation focuses on Native PPE2 training/data preparation/inference, fixed-EFC PPE2 artifact compatibility, short Native PPE2 MCMC validation using the existing four-site release, and OLMT interoperability. |
| D23 | The short MCMC chain validates operational/numerical integration only; it does not establish convergence or reproduce Iter015 scientific conclusions. |
| D24 | Extraction and verification precede performance optimization or scientific improvements. |
| D25 | Create a clean Git history. Preserve original source references and historical provenance; do not migrate OLMT Git history. |
| D26 | Keep old OLMT implementation intact during extraction and verification. |
| D27 | Preserve the scientific purpose of existing identity/numerical checks while removing absolute-path, old repository-root, and historical iteration-directory runtime dependencies. |
| D28 | Use one unified Python environment; Python 3.11 initial target; UA-Puma is the only initial validation platform. |
| D29 | User creates the initial UA-Puma environment with assistance. Environment files follow UA-Puma documentation and are prepared after dependency audit. |
| D30 | No Slurm templates are required initially. Follow the common workflow and HPC profile; task-specific scripts may be introduced later when justified. |
| D31 | No GSA migration initially. |
| D32 | Development workflow documentation is established after Session 1 completes its workflow design; the new workflow is piloted during extraction validation, not retrofitted into the initial extraction. |
| D33 | Only scientific releases are published to the project hub; routine development iterations remain in this repository. |
| D34 | Scientific model version changes with scientific formulation. A new training realization under the same formulation creates a new release realization. |
| D35 | Routine software-only changes do not belong in scientific release narrative; if a correction changes predictions, document the scientific consequence and re-evaluate. |

## Explicitly deferred

- Portable OLMT-exported snapshot interface (future Q4-B).
- Additional sites and parameter schemas.
- GSA.
- Historical standalone surrogate retraining.
- New artifact serialization format.
- GPU/PyTorch or other performance redesign.
- Perlmutter environment validation.
- EFC MCMC production calibration.
- OLMT legacy-code cleanup/removal.
- Repository-specific Slurm templates.
- Development workflow migration before Session 1 design is complete.
