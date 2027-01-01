# Tests

The initial extraction validation is organized around externally observable scientific behavior:

- `compatibility/`: legacy OLMT pickle ingestion and existing surrogate artifact loading.
- `equivalence/`: comparison against the original implementation using frozen scientific inputs and approved tolerances.
- `integration/`: Native PPE2 data preparation, training, inference, short MCMC validation, and OLMT parameter export.
- `fixtures/`: small, trusted, representative inputs and expected outputs with scientific identities.

Do not commit large production model outputs, full surrogate releases, or private HPC data as ordinary test fixtures. The exact fixture design and numerical tolerances belong in the extraction specification.
