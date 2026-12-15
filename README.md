# 7lens

**7lens helps LLMs and agents conduct better software reviews.**

7lens is a research-informed software review framework for existing LLMs and coding agents. It is designed to investigate suspected defects, technical debt and inconsistencies between requirements, architecture, code, tests, documentation and agent rules, with evidence tied to the reviewed source.

The design specifies a modular Go application with a DDD core, native Git integration, configurable review methods, an Agent Zero Linux environment for controlled experiments, and scoped Memory & Learning. It returns compact assessments and evidence references; fixes require explicit authorization.

## Project status

This repository contains the product design and specification, plus a static project presentation. Implementation has not started. Integration behavior, isolation, safe replay, format efficiency and interoperability still require executable validation. Earlier implementation files are available in Git history.

## Documentation

1. [Research](docs/RESEARCH.md): questions, methods and validation protocols.
2. [Product brief](docs/PROBLEM.md): users, problems and journeys.
3. [Specification](docs/SPEC.md): requirements, acceptance and implementation sequence.
4. [System design](docs/DESIGN.md): domain, invariants and workflows.
5. [Software architecture](docs/ARCHITECTURE.md): components, adapters and deployment.

The [document index](docs/README.md) records the source archive and documentary roles. [TODO.md](TODO.md) is the work queue; [PROGRESS.md](PROGRESS.md) records observed checks. See [AGENTS.md](AGENTS.md), [REVIEW.md](REVIEW.md) and [AI_USAGE.md](AI_USAGE.md) for contribution guidance.

## Project page

The [project presentation](https://y7-labs.github.io/7lens/) describes the purpose, context and current status. It replaces the former documentation website. Design documents remain in this repository. The page is a standalone `site/index.html`; GitHub Pages publishes only `site/`, without a documentation generator or JavaScript dependencies.
