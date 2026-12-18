# Scientific Methodology & Limitations — Normalization Analyzer Community Edition

This is a public summary of the application's scientific methodology and known limitations.
It is derived from, and consistent with, the project's internal scientific-conformity
documentation; it does not expose internal formula implementations, research-program file
paths, or private validation artifacts.

**This is a diagnostic research tool, not a trading or predictive tool.** It makes no claim
of financial accuracy, profitability, market forecasting, or formal scientific certification.

## External audit status

**`EXTERNAL_SCIENTIFIC_AUDIT: PENDING`** — no independent external mathematical audit has
been supplied as of this release. Nothing in this project's public materials should be
represented as having undergone formal independent peer review or empirical market
validation. An earlier internal commercial/strategic assessment is explicitly **not**
treated as a mathematical validation and is not cited as one.

## The four transforms

- **Z-score**: `(x − μ) / σ`
- **Min-Max**: `(x − lo) / (hi − lo)`
- **Tanh**: `tanh(x / s)`
- **Scaled Arctan**: `(2/π) · atan(x / s)`

## What "VALIDATED" means, and what it doesn't

Each of the seven diagnostic modules reports, per transform, one of:

- `VALIDATED` — independently tested and confirmed to behave as documented.
- `PARTIALLY_VALIDATED` — some but not all aspects of the check were independently
  confirmed; the gap is explicit, not implied.
- `NOT_VALIDATED` — not independently tested; never presented as if it had been.
- `NOT_APPLICABLE` — the check does not meaningfully apply to that transform (e.g. a
  saturation check against an unbounded transform).
- `UNDEFINED` — a specific input produced a mathematically undefined result (e.g. division by
  zero); reported with the reason, never silently replaced by zero or an approximation.

No module ever returns a composite "quality score" across checks, and no universal numeric
threshold is applied across every metric.

## Explicitly out of scope for this release

- Native-parameter-divergence analysis for Min-Max, Tanh, and scaled Arctan (only Z-score's
  was independently validated).
- A Min-Max parameter-equivalence class (only Z-score's affine-shift construction exists).
- A bit-exact (as opposed to machine-epsilon) error-attribution mechanism, for any transform.
- Availability-time causality specifically for Min-Max-based as-of statistics.
- Scaled Arctan's forward/inverse reconstruction-error attribution.
- Single-precision (binary32) coverage beyond one early internal experiment.

Every item above is enforced structurally in the application: the corresponding diagnostic
module returns an explicit `NOT_VALIDATED` or `NOT_APPLICABLE` result rather than a number.

## What this application does not do

- Does not clean, interpolate, impute, remove, or reorder any observation you provide.
- Does not connect to any external data source or market feed.
- Does not generate a trading signal, prediction, or forecast.
- Does not compute a composite "quality score" across diagnostics.

## Privacy & data handling (hosted Community Edition)

- Uploaded files are validated, processed, and then deleted immediately — not retained on
  disk beyond the request that processed them.
- Processed dataset values are held in memory only for the duration of your browser session
  and are cleared on server restart; there is no database of uploaded datasets.
- No telemetry or analytics is collected by the application itself by default.
- Each browser session's data is isolated from every other session's data.

## Reproducibility and provenance

Every formula in this application traces to a single, version-pinned internal scientific
baseline. The application's internal validation program re-verifies this fingerprint on every
release; this repository states the outcome (match confirmed) without publishing the private
research artifacts themselves.
