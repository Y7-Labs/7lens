# Review guidance

Review changes against the [ETF v1.5 baseline](docs/README.md). Report concrete defects with file locations, triggering conditions and consequences. Distinguish observed facts from assumptions and open implementation work.

Check preservation of product intent and stable acceptance identifiers; domain authority and policy boundaries; source/revision provenance and evidence freshness; scoped memory access, evaluation and promotion; Git isolation; uncertain external effects; explicit fix authority; and honest capability claims. Documentation imports must preserve candidate qualifications and unexecuted gates.

Use [SPEC](docs/SPEC.md) for acceptance, [DESIGN](docs/DESIGN.md) for domain behavior and [ARCHITECTURE](docs/ARCHITECTURE.md) for software boundaries. Check live status in [TODO](TODO.md) and actual command evidence in [PROGRESS](PROGRESS.md). An open implementation requirement alone is not a newly introduced defect. Do not infer owner approval from this document or an assisted review.
