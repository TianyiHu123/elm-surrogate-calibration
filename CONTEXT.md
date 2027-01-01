# Scientific and Domain Context

## Purpose

This repository separates reusable ELM surrogate and parameter-calibration capabilities from the ELM execution framework. It supports scientific emulation and parameter inference while leaving native ELM simulation management in OLMT.

## Scientific model

The supported surrogate is a sequential three-stage chain:

1. **Spinup:** predict terminal soil organic carbon and nitrogen (TOTSOMC, TOTSOMN) from the 18 ELM parameters and site-level descriptors/climatology.
2. **GPP:** predict hourly gross primary productivity using parameters, site descriptors, forcing/time features, and **predicted** spinup C/N.
3. **SR:** predict hourly soil respiration using parameters, site descriptors, forcing/time features, **predicted** spinup C/N, and **predicted** GPP.

True upstream ELM targets are supervised targets during training; they must not replace predicted upstream values in the ordinary chained inference path.

The established feature engineering, parameter ordering, member/site alignment, no-leap calendar handling, GPP gate, transforms, scalers, likelihoods, priors, and numerical behavior are part of the extraction baseline. Their exact definitions must be recovered from the accepted source and frozen scientific releases, not reconstructed from memory.

## Scientific domain

- Sites: ABBY, JERC, OSBS, RMNP, SOAP, TALL, TEAK, WREF, YELL.
- Parameter schema: registered 18-parameter soil-BGC schema, preserving exact order, bounds, transforms, and conditional constraints.
- Supported model families: Native PPE1, Native PPE2, and fixed-EFC PPE2.
- Initial complete extraction validation: Native PPE2.
- Existing fixed-EFC PPE2 release: compatibility validation without retraining or format conversion.
- Initial calibration validation: short Native PPE2 chain using the existing four-site Native PPE2 surrogate and corresponding scientific inputs.

The nine-site domain and 18-parameter schema are the initial supported scope. Additional sites and scientific parameter schemas are future development, not extraction requirements.

## Scientific distinctions to preserve

- Native and fixed-EFC model families are distinct scientific treatments, not interchangeable artifacts.
- A shared release basename such as `release_0001` is not a unique scientific identity. Identify a release by its family/treatment and immutable release identity.
- EFC is a fixed training treatment, not an extra surrogate input coordinate. The fixed-EFC PPE2 terminal C/N reflects the documented 50-year EFC adjustment; it must not be described as demonstrated equilibrium.
- Historical TOTSOMN definitions from older standalone/forcing surrogates must not be silently merged with the current three-stage soil-pool target definition.
- Surrogate agreement with parent ELM outputs, observational agreement, calibration fit, and full-ELM performance are distinct scientific claims.

## Calibration

Calibration supports the existing PPE1 and PPE2 scientific prior formulations through explicit, validated components. Preserve PPE2 conditional k_s4 support and normalization, conditional leaf/root C:N constraints, coordinate transformations and Jacobians, likelihood definitions, observation alignment, fixed uncertainty inputs, and site-specific posterior structure.

The initial extraction must not redesign priors, likelihoods, uncertainty estimates, sampler behavior, or parameter definitions.

## Scientific release philosophy

A release is a complete three-stage chain containing the spinup, GPP, and SR models plus the scientific information needed to use and interpret them.

Release documentation is scientifically oriented: formulation, treatment, sites, parameter schema, training data/population/splits, feature and target definitions, uncertainty, evaluation, intended use, and limitations. Routine refactoring, import fixes, plotting corrections, and irrelevant commit metadata do not belong in the scientific release narrative.

Distinguish:
- **Scientific model version:** changes when scientific formulation changes.
- **Release realization:** a new trained realization under an existing formulation.

A software correction that changes predictions must document the scientific consequence and trigger appropriate re-evaluation. A software-only correction with no scientific effect does not independently create a scientific model version.

## Glossary

| Term | Meaning |
|---|---|
| Three-stage chain | Spinup C/N → GPP → SR sequential surrogate |
| ELM case pickle | Legacy serialized OLMT case object; input compatibility only |
| Snapshot | Validated, reusable NetCDF/JSON representation of prepared ELM training inputs |
| Surrogate release | Immutable full-chain scientific product |
| Treatment | Scientific model treatment, such as native or fixed EFC |
| Parameter schema | Registered ordered parameter definitions and scientific constraints |
| Experiment configuration | Task-oriented declaration of experiment identity, input/output paths, and operation settings |
| Calibration release | Exact surrogate, observation, prior, and other scientific inputs used for a calibration |
