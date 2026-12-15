# 7lens

**7lens helps LLMs and agents conduct better software reviews.**

7lens is a research-driven software review framework for existing LLMs and coding agents. It is designed to investigate and reproduce defects, hunt technical debt, and check alignment between requirements, architecture, code, tests, documentation and agent rules. With authorization, it prepares corrections and verifies their outcomes against the reviewed source.

A controlled Memory & Learning loop retains review experiences, project knowledge and evaluated procedures. The goal is to improve future reviews through validated outcomes, baseline comparisons and trusted promotion, with fresh evidence required when the source changes.

The design specifies a modular Go application with a DDD core, native Git integration, configurable review methods, an Agent Zero Linux environment for controlled experiments, and scoped Memory & Learning. It returns compact assessments and evidence references; fixes require explicit authorization.

## Project status

This repository contains the product design and specification, plus a static project presentation. Implementation is in progress. Integration behavior, isolation, safe replay, format efficiency and interoperability still require executable validation. Earlier implementation files are available in Git history.

## Documentation

1. [Research](docs/RESEARCH.md): questions, methods and validation protocols.
2. [Product brief](docs/PROBLEM.md): users, problems and journeys.
3. [Specification](docs/SPEC.md): requirements, acceptance and implementation sequence.
4. [System design](docs/DESIGN.md): domain, invariants and workflows.
5. [Software architecture](docs/ARCHITECTURE.md): components, adapters and deployment.

The [document index](docs/README.md) records the source archive and documentary roles. [TODO.md](TODO.md) is the work queue; [PROGRESS.md](PROGRESS.md) records observed checks. See [AGENTS.md](AGENTS.md), [REVIEW.md](REVIEW.md) and [AI_USAGE.md](AI_USAGE.md) for contribution guidance.

## Project page

The [project presentation](https://y7-labs.github.io/7lens/) describes the purpose, context and current status. It replaces the former documentation website. Design documents remain in this repository. The page is a standalone `site/index.html`; GitHub Pages publishes only `site/`, without a documentation generator or JavaScript dependencies.

## Legacy 7review

7review is the earlier implementation. The new 7lens design starts independently; the legacy source is retained in Git history for reference.

| Branch history | Last revision containing the legacy implementation |
| --- | --- |
| `main`, before the documentation-only reset | [ab57e83](https://github.com/Y7-Labs/7lens/tree/ab57e83749894893c216f8d34e69a3aa6848bb29) |
| `develop`, before the documentation-only reset | [ab57e83](https://github.com/Y7-Labs/7lens/tree/ab57e83749894893c216f8d34e69a3aa6848bb29) |

The last original 7review baseline was [79826c7](https://github.com/Y7-Labs/7lens/commit/79826c7a84afa4ea774d2e7c13a0fbe928d7f131), following the last runtime change, [44d59e6: inspect exact model actions](https://github.com/Y7-Labs/7lens/commit/44d59e6f3377bf652a3ebb0e17e1561c61117ecd). These links point to immutable historical revisions; current `main` and `develop` follow the new 7lens design.
