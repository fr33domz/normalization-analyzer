# Security Policy

This repository contains no source code (see the main [README](README.md)); this policy
covers the hosted Normalization Analyzer Community Edition web tool.

## Reporting a vulnerability

Please report suspected security issues privately — do not open a public GitHub issue with
exploit details. Use GitHub's private security-advisory flow on this repository, or the
contact channel published on the Chronexium Labs website, whichever is current at the time
of your report. Include a description, reproduction steps against the hosted tool, and the
date/time of testing.

## Scope

**In scope:** anything exploitable against the publicly hosted tool itself — crashes,
resource exhaustion, cross-session data leakage, injection vulnerabilities in the web
interface, or exposure of another user's uploaded data.

**Out of scope:** the mathematical correctness of a normalization formula or diagnostic
metric (see [SCIENTIFIC_METHODOLOGY.md](SCIENTIFIC_METHODOLOGY.md) for known, disclosed
limitations — these are tracked separately, not as security issues), and any system outside
the Normalization Analyzer hosted tool itself.

## Known, disclosed status (not vulnerabilities)

`EXTERNAL_SCIENTIFIC_AUDIT: PENDING` — see [SCIENTIFIC_METHODOLOGY.md](SCIENTIFIC_METHODOLOGY.md).
This is a transparency statement about validation coverage, not a security finding.
