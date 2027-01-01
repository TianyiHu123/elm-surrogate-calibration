# Extraction Validation and Migration Strategy

## Validation scope

### 1. Native PPE2 complete extraction validation

Use the existing four-site Native PPE2 scientific inputs and reference implementation to validate:

- OLMT case-pickle ingestion and normalized internal data.
- ELM-output training-data preparation and snapshot publication.
- Three-stage training and full-chain artifact creation.
- End-to-end C/N → GPP → SR inference.
- Scientific equivalence against the original implementation.
- Scientific release packaging.

This is the primary end-to-end extraction validation.

### 2. Fixed-EFC PPE2 artifact compatibility

Use the existing four-site fixed-EFC PPE2 release:

- Load the existing artifacts without retraining or format conversion.
- Validate feature, parameter, time/calendar, treatment, and inference contracts.
- Compare representative end-to-end predictions against the original implementation.

EFC is a fixed scientific treatment. Its terminal C/N definition and adjustment history must remain those of the frozen release.

### 3. Native PPE2 MCMC calibration validation

Use the existing four-site Native PPE2 surrogate release and its matching scientific inputs:

- Validate prior support and density, including PPE2 conditional k_s4 and C:N constraints.
- Compare likelihood/posterior evaluations at identical physical parameter vectors against the original implementation.
- Run a deliberately short chain.
- Validate sampler execution, checkpoint/restart, basic diagnostics, and parameter export.
- Verify the exported parameter text/NetCDF is consumable by OLMT.

A short chain is an integration test only. It does not establish convergence, posterior validity, or scientific improvement.

### 4. OLMT interoperability

- Read representative trusted production ELM case pickles without importing the full OLMT package.
- Verify extracted parameters, site/member/time identities and required model data.
- Preserve the existing parameter text/NetCDF output contract.
- Verify parameter ordering, PFT indexing, dimensions, dtype/precision and unrelated NetCDF content.
- Verify that OLMT can consume the exported parameter files in a subsequent ELM workflow.

## Numerical equivalence

Use the existing scientifically defensible numerical comparison policies. Do not demand bitwise identity across all environments. Do not weaken tolerances to make a test pass.

Require exact equality or exact identity checks for discrete scientific contracts such as parameter ordering, member/site identities, timestamps where integer/categorical, schema versions, treatment identity, and release references.

Compare stage-level outputs and full-chain outputs separately. For calibration, compare component likelihood contributions and total posterior at identical physical parameter vectors before attempting short sampling.

Preserve the existing one-member-at-a-time inference behavior where required by float32/batch sensitivity. Do not introduce batching changes during extraction.

## Compatibility families

| Family | Initial validation |
|---|---|
| Native PPE1 | Supported artifact family; no dedicated full extraction validation campaign |
| Native PPE2 | Complete training, inference, and calibration integration validation |
| Fixed-EFC PPE2 | Existing artifact loading and inference compatibility validation |

## Migration strategy

1. Establish the clean new repository and initial architecture package.
2. Audit dependencies and prepare the unified Python 3.11 UA-Puma environment.
3. Validate the environment on a UA-Puma compute node before extraction.
4. Extract reusable three-stage data, training, inference, calibration, and export capabilities without changing scientific behavior.
5. Replace OLMT-root, absolute-path, historical iteration-directory and runtime Git-history dependencies with explicit configuration, packaged scientific resources, or validated artifact identities while preserving their scientific checks.
6. Verify the compatibility adapter using real production pickle fixtures.
7. Run the validation matrix above against the original reference implementation.
8. Keep the original OLMT implementation unchanged on its existing feature branch. Do not remove or rewrite it as part of this extraction.
9. Once extraction equivalence passes, introduce the Session 1 common development workflow for the validation phase and evaluate its usefulness. The workflow specification remains owned by Session 1.
10. Only after extraction and verification are complete should performance or scientific-method improvements begin.

## Evidence requirements

The final specification must define the exact reference inputs and expected outputs, their scientific identities, and the numerical tolerances. Large production data should remain on HPC; retain compact, representative fixtures for repeatable compatibility tests.

The audit has not yet deserialized production pickles or executed the pipeline. Those are validation tasks, not claims already satisfied by this document.
