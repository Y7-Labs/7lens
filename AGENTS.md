# Working on 7lens

7lens is a new software review product. This repository currently contains its design, specification and a static project presentation in `site/index.html`. Read [TODO.md](TODO.md), [SPEC.md](docs/SPEC.md) and [PROGRESS.md](PROGRESS.md) before implementation.

## Documentary responsibilities

- [PROBLEM.md](docs/PROBLEM.md) owns product purpose, users and journeys.
- [SPEC.md](docs/SPEC.md) is the sole behavioral specification, acceptance and implementation-sequence owner.
- [DESIGN.md](docs/DESIGN.md) owns domain semantics and invariants.
- [ARCHITECTURE.md](docs/ARCHITECTURE.md) owns software boundaries and technology placement.
- [RESEARCH.md](docs/RESEARCH.md) owns hypotheses and experiment protocols.
- [TODO.md](TODO.md) is the sole live queue; [PROGRESS.md](PROGRESS.md) records observed commands, results, failures and limitations.

Follow Frame, Design, Build and Verify. Preserve the supplied decisions, stable requirement identifiers, candidate qualifications and open technical gates. Do not silently expand scope, introduce a competing specification or invent implementation status. Earlier source in Git history does not constrain this design.

Use 7lens as the product name. The source archive's framework label is not the name of the product or design. Public documentation uses plain English and simple punctuation.

Follow [REVIEW.md](REVIEW.md) and [AI_USAGE.md](AI_USAGE.md). For material assisted contributions, record actual work and evidence in one dated file under `docs/ai-usage/`; leave owner review and closure pending until actually recorded. Never claim tests, integration capabilities or human approval from a model assertion.
