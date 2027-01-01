# Architecture Overview

**Status:** Accepted architecture direction; detailed implementation specification pending.

## Repository responsibilities

| Responsibility | Owner |
|---|---|
| ELM configuration, build, execution, PPE simulations, restart/history production | `elm-olmt` |
| Read ELM outputs and legacy case pickles; prepare surrogate training data | This repository |
| Three-stage training, validation, inference, artifact loading/writing | This repository |
| PPE1/PPE2 calibration, priors, likelihoods, MCMC, diagnostics, parameter export | This repository |
| Raw NEON observation extraction and upstream processing | Existing observation-processing workflows |
| Calibration-specific observation loading, alignment, validation, likelihood operators | This repository |
| Shared execution lifecycle, recovery, accounting, reporting, handoff, and HPC policy | Session 1 common workflow and selected HPC profile |
| Scientific release publication and project-wide discovery | E3SM Soil BGC project hub (Session 3) |

The extracted repository must not require an `elm-olmt` checkout at runtime.

## Data boundaries

### ELM input ingestion

Use two ingestion layers that produce a common internal representation:

1. **Legacy OLMT pickle adapter:** deserialize trusted project-generated ELM case pickles without importing the full OLMT package; normalize the required fields into the repository's internal data representation.
2. **Scientific snapshot/data loader:** load and validate prepared NetCDF/JSON snapshots independently of the legacy pickle format.

The first extraction uses the legacy adapter (Q4-A). A future OLMT exporter producing portable snapshots (Q4-B) may replace or supplement it. Keep pickle-specific behavior isolated.

### Training-data preparation

The repository owns the complete three-stage ELM training-data preparation pipeline, following the established three-stage preparation workflow:

- Locate ELM histories, restarts, forcing, parameter metadata, and site/case information from task configuration.
- Validate site/member/parameter/time correspondence and completeness.
- Prepare spinup C/N targets, forcing features, GPP/SR targets, and site descriptors.
- Preserve units, no-leap calendar/time alignment, member identity, and feature ordering.
- Publish validated, reusable NetCDF/JSON snapshots.
- Allow preparation and training to execute independently; training consumes the validated snapshot.

### Observation inputs

Raw NEON data processing remains outside this repository. This repository loads prepared observation releases and owns calibration-specific transformations, time alignment, quality masks, uncertainty handling, validation, and likelihood operators.

### OLMT output interface

Preserve the existing parameter text and NetCDF export contract. Do not write modified native ELM case pickles. Validate parameter ordering, PFT/member indexing, dimensions, dtype/precision, and preservation of unrelated NetCDF content. OLMT remains responsible for consuming the exported parameter files in subsequent ELM runs.

## Configuration and drivers

Use one declarative, task-oriented experiment configuration consumed by separate operation-specific drivers (data preparation, training, inference, calibration). Each driver validates the relevant sections plus shared scientific identity.

- Input and output paths are written directly in each task configuration.
- No mandatory machine path-mapping profile.
- No implicit default site, case, PPE, treatment, observation release, or data source.
- CLI selects the operation and configuration file; explicit overrides must be recorded in the resolved execution record.
- Calibration explicitly references immutable surrogate, observation, prior, and parameter-schema identities.
- The registered 18-parameter schema is selected by ID/version; experiment configuration does not redefine its bounds or scientific constraints.

## Scientific artifact boundaries

- A surrogate release contains the complete spinup/GPP/SR chain as one immutable scientific product.
- Stage artifacts may be separate files within the full-chain release.
- Native PPE1, Native PPE2, and fixed-EFC PPE2 are distinct supported model families.
- Existing artifact serialization/loading contracts are retained initially; no artifact-format migration is bundled with extraction.
- A new trained realization receives a new release realization. Scientific formulation changes receive a new scientific model version.
- Scientific release documentation records scientifically meaningful formulation, data, uncertainty, evaluation, intended use, and limitations—not routine software commit history.

## Environment and HPC

- One unified Python environment.
- Python 3.11 initial target.
- UA-Puma only for initial environment and extraction validation.
- User creates the initial environment with assistance; environment files are prepared after dependency audit.
- Follow the UA-Puma documentation for environment installation and compute-node execution.
- No Slurm templates or independent scheduler policy are required initially. Common workflow and HPC profile own lifecycle and site mechanics.

## Development workflow integration

Do not copy the old OLMT `development/` tree into this repository during initial architecture setup. Session 1 owns the common workflow design and its specification. Session 1's saved checkpoint establishes a common iteration contract, bounded agent repair authority, separate accounting/report/handoff responsibilities, and the ownership split between workflow and HPC profile; its exact contract fields, default repair classes, monitoring fallbacks, allocation-budget rules, and migration details remain to be finalized there.

The extraction must not invent a competing workflow. The intended integration point is the **extraction validation phase**: first establish the new repository and its scientific implementation baseline, then install the accepted common workflow before running the Native PPE2 complete validation, fixed-EFC compatibility validation, and short MCMC validation. This lets the workflow govern real surrogate/MCMC work without making the initial repository bootstrap or mechanical extraction depend on unfinished policy. If Session 1's final workflow specification changes this sequencing, reconcile the shared decision before writing the extraction specification.
