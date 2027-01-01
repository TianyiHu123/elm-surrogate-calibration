# ELM Surrogate and Calibration

Independent development of the ELM three-stage surrogate and parameter-calibration framework.

This repository owns scientific data preparation from ELM outputs, three-stage surrogate training and inference, PPE1/PPE2 calibration, diagnostics, and calibrated-parameter export. It does **not** run ELM. ELM configuration, builds, simulations, and ensemble execution remain in [elm-olmt](https://github.com/TianyiHu123/elm-olmt).

## Initial scope

- Three-stage model: spinup soil C/N → GPP → soil respiration (SR).
- Nine NEON sites: ABBY, JERC, OSBS, RMNP, SOAP, TALL, TEAK, WREF, YELL.
- Registered 18-parameter soil-BGC schema.
- Native PPE1, Native PPE2, and fixed-EFC PPE2 model families.
- Training-data preparation from ELM outputs.
- Training, full-chain inference, PPE1/PPE2 calibration, diagnostics, and OLMT-compatible parameter export.
- Legacy OLMT case-pickle input through an isolated compatibility adapter.

GSA and older standalone surrogate training pipelines are not part of the initial extraction.

## Scientific and migration principles

1. Extract first; do not combine extraction with performance or scientific-method improvements.
2. Preserve the existing scientific behavior and supported artifact contracts.
3. Keep the old implementation on its existing `elm-olmt` feature branch for historical reference; do not remove or modify it as part of this work.
4. Use explicit task-oriented configuration for experiment identity and input/output paths.
5. Reference immutable upstream scientific releases explicitly.
6. Publish scientific releases to the project hub; keep routine development iterations in this repository.

## Current status

Architecture discovery is complete in principle. The next steps are to complete the formal specification, prepare and validate the UA-Puma Python environment, and then plan extraction implementation. The new common development workflow will be introduced for the extraction validation phase, not imposed retroactively on the initial extraction work.

## Documentation

- [Architecture overview](docs/architecture/overview.md)
- [Accepted decisions](docs/architecture/decisions.md)
- [Validation and migration strategy](docs/architecture/validation.md)
- [Scientific context](CONTEXT.md)
- [Environment preparation](environment/README.md)

The formal implementation specification will be added after the final architecture review and coordination with Session 1's workflow design.
