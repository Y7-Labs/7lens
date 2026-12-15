# 7lens

**7lens helps LLMs and agents conduct better software reviews.**

7lens is a new research-informed software review framework. An agent requests a review; 7lens coordinates evidence-based investigation, controlled experiments in an Agent Zero Linux environment, and scoped Memory & Learning, then returns compact results with evidence references.

## Current baseline

The new product design is recorded as ETF v1.5, dated 2026-12-15. It specifies a modular Go application with a DDD core, native Git integration, configurable review methods, and controlled fixes. These are design contracts, not delivered capability claims. Agent Zero control/isolation, safe replay, TOON benefit and adapter interoperability still require executable validation.

Existing source code and earlier documentation describe 7review. Reuse is a future engineering decision; the existing package layout and deployment do not constrain the new design. This documentary update changes no runtime code.

## Documentation

Read the [ETF v1.5 index and source manifest](docs/README.md), then:

1. [Research](docs/RESEARCH.md): hypotheses, methods and validation protocols.
2. [Product brief](docs/PROBLEM.md): purpose, users and product journeys.
3. [Specification](docs/SPEC.md): requirements, acceptance and implementation sequence.
4. [System design](docs/DESIGN.md): domain, invariants and workflows.
5. [Software architecture](docs/ARCHITECTURE.md): software boundaries, adapters and deployment.

[Work queue](TODO.md), [observed evidence](PROGRESS.md), [agent guidance](AGENTS.md), [review guidance](REVIEW.md), and [contribution provenance](AI_USAGE.md) follow the documentary roles used by Tak. No new-product implementation work has started in this update.
