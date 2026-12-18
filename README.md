# Normalization Analyzer — Community Edition

A free diagnostic tool from [Chronexium Labs](https://REPLACE_WITH_CHRONEXIUM_LABS_URL) for
examining how four widely-used normalization methods — **Z-score**, **Min-Max**, **Tanh**,
and **scaled Arctan** — actually behave on your data, before you build anything on top of
them.

> **This is a diagnostic research tool, not a trading or predictive tool.** It makes no claim
> of financial accuracy, profitability, market forecasting, or formal scientific
> certification. External mathematical audit status: **PENDING** — see
> [Scientific Methodology & Limitations](SCIENTIFIC_METHODOLOGY.md).

> **This repository is documentation and product information only.** The application's
> source code is proprietary and is not published here or anywhere public. The tool itself
> runs as a free hosted web application — see **Try it** below.

## What it does

Pick a transform, pick a dataset (your own CSV or one of six built-in synthetic
demonstrations), and run up to seven diagnostic checks against it:

| Module | What it checks |
|---|---|
| Numerical Integrity | Forward/inverse round-trip error |
| Multiscale Analyzer | Aggregate-then-normalize vs. normalize-then-aggregate consistency |
| Saturation Analyzer | How much of your data collapses near a bounded transform's limits |
| Collision Analyzer | How much distinct information is lost to aggregation/normalization |
| Inverse Conditioning | Reconstruction error from inverting the transform |
| Temporal Integrity | Causality and late-arrival violations (for time-stamped data) |
| Rolling Window Analyzer | Warm-up-period behavior for streaming/rolling use |

Every result carries an explicit status — `VALIDATED`, `PARTIALLY_VALIDATED`,
`NOT_VALIDATED`, `NOT_APPLICABLE`, or `UNDEFINED` — never a bare number presented as equally
trustworthy across every transform/module combination. See
[Scientific Methodology & Limitations](SCIENTIFIC_METHODOLOGY.md) for exactly what that means
and what remains explicitly out of scope.

## Try it

The Community Edition is currently in private beta.

Planned public access: https://lab.chronexiumlabs.org

Public availability will be announced after deployment
and access-control verification.

**Free, hosted, no account required.** → `https://chronexium.labs/tools/normalization-analyzer`
*(placeholder — filled in once the hosted deployment described in this repository's release
process is actually live; see [CHANGELOG](CHANGELOG.md) for status)*

- Upload a CSV or pick a synthetic demonstration dataset.
- Choose a transform and its parameters.
- Run any of the seven diagnostic modules.
- Export your results as JSON or CSV.
- Nothing you upload is retained after your session ends — see
  [Scientific Methodology & Limitations](SCIENTIFIC_METHODOLOGY.md#privacy--data-handling).

## Screenshots

*Pending real browser-rendered captures from a verified staging/production deployment — see
[`screenshots/README.md`](screenshots/README.md) for current status. No placeholder or
simulated image is included in place of a real one.*

## Validation summary

See [VALIDATION_RESULTS.md](VALIDATION_RESULTS.md) for what has actually been tested and
confirmed, and what has not.

## Scientific methodology & limitations

See [SCIENTIFIC_METHODOLOGY.md](SCIENTIFIC_METHODOLOGY.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Security / responsible disclosure

See [SECURITY.md](SECURITY.md).

## License

This repository's own documentation content is © Chronexium Labs. The Normalization
Analyzer application itself is proprietary software; its source code is not published. Use
of the free hosted tool is subject to terms published alongside it at the hosted URL above.
See [LICENSE_NOTICE.md](LICENSE_NOTICE.md).

## Chronexium Labs

Normalization Analyzer is one of Chronexium Labs' scientific tools. Learn more at
`https://REPLACE_WITH_CHRONEXIUM_LABS_URL`.
