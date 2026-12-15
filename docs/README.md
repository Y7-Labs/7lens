# 7lens product design

Document control: product design from source edition 1.5, recorded on 2026-12-15. Original proposal, candidate and validation qualifications remain in force; recording this edition does not establish implementation or release readiness. See [documentation governance](README.md#documentation-governance).

**Edition:** 1.5 : Greenfield product specification (scoped Memory & Learning domain)\
**Date:** 2026-12-15\
**Status:** Proposed product/design baseline; not an implementation report.

> **7lens helps LLMs and agents conduct better software reviews.**

This folder designs **7lens as a new product**. It does not assume the package layout or deployment model of the earlier 7review. Earlier code, research and documentation are valuable references, not mandatory architecture.

## Read in this order

| Design activity | File | Main question |
|---|---|---|
| Research (continuous) | `RESEARCH.md` | Which methods and technologies are justified, and how will we measure them? |
| Frame | `PROBLEM.md` | Why does 7lens exist, for whom, and what does it deliver? |
| Frame | `SPEC.md` | What must the system demonstrably do? |
| Design | `DESIGN.md` | What is the domain, how does a review work, and what are its invariants? |
| Design | `ARCHITECTURE.md` | How will a Go system implement those responsibilities and integrate external capabilities? |

## Scope of this edition

- Evidence-driven, research-informed software review, debt hunting, cross-artifact alignment, controlled fixes and verification.
- The **seven levels** as one flexible review method, not seven agents or microservices.
- A **DDD, object-oriented Go domain**, with enforced invariants and controlled autonomy.
- Configurable team policies, methods, lenses, checks, risk, approval, presentation tone and resource budgets.
- Context compilation and a lightweight, version-aware **software knowledge ontology**.
- **Memory & Learning bounded context**: episodic, semantic and procedural memory with separate investigation, code-domain, repository, project and organization/team scopes; a controlled feedback loop improves methods without promoting guesses to facts.
- **Agent Zero as the integrated Linux computer** used to inspect, run, reproduce and test software, coordinated directly by 7lens after one tool call from the calling agent.
- Agent-facing interfaces: JSON-schema tool calls and responses, MCP, CLI/SDK, portable Agent Skills; optional ACP and A2A adapters.
- **TOON**, Token-Oriented Object Notation, as an optional LLM-facing encoding, **not** a replacement for JSON tool contracts or evidence storage.
- **Hronika-inspired investigation history**: inspect checkpoints, resume, fork an investigation, and replay recorded operations only under matching conditions; never confuse a context rewind with undoing Linux/Git effects.
- Resource controls and compact, evidence-linked responses.
- **Native Git integration** for diffs, dirty worktrees, revisions, isolated fixes and freshness, distinct from Agent Zero execution and investigation checkpoints.

## Read this carefully

**Committed direction** = the product choices made in design discussions. **Candidate** = a possible implementation or integration requiring a technical proof. **Guarantee** = a behavior that must be verified by acceptance tests before release. None of the code samples in this folder claims an existing Agent Zero API or a running implementation.

## Decision summary

| Choice | Position |
|---|---|
| Runtime design | Modular monolith, Go, DDD and composition; no required distributed control plane |
| Review authority | 7lens domain and trusted policy, never the calling LLM or execution environment |
| Linux environment | Agent Zero as primary intended integration; exact control surface requires validation |
| Git | Native source control boundary: repository state, diff, worktree, patch base and freshness |
| Public tool exchange | JSON Schema and structured JSON responses |
| LLM context exchange | JSON or TOON selected by measured quality, tokens and compatibility |
| Agent support | MCP + CLI/SDK first; ACP/A2A adapters when valuable; Agent Skills as portable methods |
| Knowledge | Typed relations and provenance, no mandatory RDF/OWL graph service |
| Memory | Independent Memory & Learning bounded context; episodic/semantic/procedural records indexed by overlapping investigation, domain, repository, project and team scopes |
| Learning | Evaluate outcomes, propose method changes, verify against baselines, promote only under policy; preserve rollback |
| Investigation history | Hronika-inspired checkpoint inspection, qualified resume, fork and recorded replay; separate from Git and real workspace state |
| Fixes | Explicitly authorized; testing a patch does not imply applying/merging it |

## Normative reading

The **PRD** states product intent. The **SRS** states acceptance conditions. The **System Design** owns domain meaning and behavior. **Software Architecture** owns technology and placement. **Research** explains empirical choices. When documents conflict, correct the document closest to the responsibility instead of inventing a second rule.

## References

- Prior implementation (comparative reference): https://github.com/Y7-Labs/7lens
- Earlier architecture overview: https://deepwiki.com/Y7-Labs/7review
- TOON spec: https://github.com/toon-format/spec/blob/main/SPEC.md
- Agent Zero: https://github.com/agent0ai/agent-zero
- MCP: https://modelcontextprotocol.io/
- A2A: https://a2a-protocol.org/latest/specification/
- Agent Client Protocol: https://agentclientprotocol.com/

## Source edition 1.5: Memory & Learning across the design

Long-term learning is a **product behavior and bounded context**, not an isolated feature or an append-only section. Its scopes overlap (domain ↔ repository ↔ project); all six documents specify rules for ownership, sharing, transfer and evaluation:

| Document | What it now specifies |
|---|---|
| `RESEARCH.md` | Memory transfer research, baselines, measured improvement, scope leakage and poisoning/staleness experiments |
| `PROBLEM.md` | User journeys across investigation/domain/repository/project scopes, reusable procedures, visible benefits and sharing controls |
| `SPEC.md` | Normative scoped retrieve → observe → consolidate → evaluate → approve/share → reuse contract, invariants and cross-repository acceptance cases |
| `DESIGN.md` | Memory & Learning bounded context, aggregate/authority boundaries, scoped ontology/episode/procedure relationships and cross-scope workflows |
| `ARCHITECTURE.md` | Local-first scope-aware persistence, Go domain objects/ports, cross-repository retrieval, testing and the memory-disabled path |
| `README.md` | Product decisions, bounded-context scope model, dependencies and validation status |

**One flow:** caller requests review → 7lens resolves Git/policy → retrieves scoped project knowledge and evaluated procedures → investigates in Agent Zero → validates evidence → stores episode → evaluates candidate improvements → trusted promotion → reuse in later reviews with fresh validation. The calling agent receives a compact result; detailed history stays on demand.

**Scope rule:** Long-term is not a global access scope. Repository and code-domain membership can overlap; sharing a generalized procedure requires permission, evidence and removal of private detail. Review evidence remains tied to its original revision.

**What is not learning:** Git revisions track code, Hronika-inspired checkpoints track investigation history, and Agent Zero holds the Linux workspace. None of these alone equals procedural or long-term review memory. A historical finding is not current evidence, and an approved procedure does not grant permissions.

## Adversarial closure record

This edition closes **design/specification gaps** found in the previous adversarial review: dirty Git overlay semantics, isolation/host/network/secrets, untrusted repository instructions, approval boundaries, uncertain retries, evidence-qualified conclusions, Hronika checkpoint side effects, protocol distinctions, TOON lossless fallback, and missing artifact access controls. The SRS invariant identifier collision was removed and additional adversarial acceptance cases were added. Source-backed Agent Zero integration facts now distinguish conversational APIs from actual remote Linux execution.

**Validation versus implementation:** corrected documents are not proof that sandbox containment, Agent Zero per-action control, replay or protocol interoperability work in production. Those facts require executable experiments. All such items are explicitly gated by acceptance cases; there are no unqualified "green" security/compatibility claims.

## Final review notes

Native Git integration has been made explicit in the PRD, SRS, system design and architecture, including capture and faithful recreation of dirty worktree inputs. Review source history, investigation checkpoints and Linux execution state remain distinct. Fix approval requires trusted authority, not a self-declared model token. A passing test is evidence only for the observed command, environment and source version; it does not establish universal correctness.

**Hronika reference:** the product-level principle of checkpointed agent investigations is now explicit across PRD, SRS, System Design and Architecture. This does not require Hronika itself as a runtime dependency. Any earlier ambiguous reference to « ironie » is not treated as a separate requirement without confirmation.

**Remaining executable gates:** Agent Zero per-action control and actual runtime isolation, verified safe replay, TOON model/task quality and token benefit, and adapter interoperability. Design contracts have been specified, but these checks cannot truthfully be marked passed from document research alone. The design documents specify desired behavior, not verified integrations.

## Documentation governance

This branch contains only the new 7lens design and its documentary guidance. The previous implementation, deployment, documentation site and conflicting specifications have been removed. Prior code remains accessible in Git history. The six documents imported from source edition 1.5 define the new product; they do not report an implemented system.

7lens is the product name. The framework acronym in the source archive name is not a product name, design title or release designation.

The documentary model follows [Tak docs](https://github.com/Y4NN777/tak/tree/20ac235d756f7ea192bbd5cf427056c2459395c8/docs) and its documentation/evidence governance at that revision. Tak's technology, product requirements and story identifiers are not imported.

| Responsibility | Canonical document |
| --- | --- |
| Continuous research, hypotheses and experiments | [RESEARCH.md](RESEARCH.md) |
| Product purpose, users and journeys, the PRD | [PROBLEM.md](PROBLEM.md) |
| Sole behavioral specification, acceptance IDs and implementation sequence, the SRS | [SPEC.md](SPEC.md) |
| Domain meaning, boundaries, lifecycle and invariants | [DESIGN.md](DESIGN.md) |
| Software responsibilities, adapters and deployment | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Live work queue and status | [TODO.md](../TODO.md) |
| Observed commands, results, failures and limitations | [PROGRESS.md](../PROGRESS.md) |
| Agent and review guidance | [AGENTS.md](../AGENTS.md), [REVIEW.md](../REVIEW.md) |
| Contribution provenance | [AI_USAGE.md](../AI_USAGE.md) and dated records in `ai-usage/` |

Follow Frame, Design, Build and Verify. Preserve requirements and identifiers. Correct conflicts in the document that owns the responsibility. Do not add competing specifications, roadmaps or per-story status documents. Do not infer implemented behavior from a design, code sample, fixture or historical runtime test. Do not mark an acceptance case passing without current observed evidence.

The nine vertical slices from architecture section 14 are preserved in SPEC section 12 so that sequencing has one owner. No new product requirement or implementation story is introduced here. Build remains pending; technical gates in the source documents stay open.

## Source manifest

Source archive: `7lens-ETF-memory-domain-v1.5.zip`.

Archive SHA-256: `c2ad11de272568471a5fd2e1487b93eecb6665b4e0965eddf3db06b84db897e1`.

| ZIP member under `7lens-ETF/` | Canonical destination |
| --- | --- |
| `00-Research.md` | [RESEARCH.md](RESEARCH.md) |
| `01-PRD.md` | [PROBLEM.md](PROBLEM.md) |
| `02-SRS.md` | [SPEC.md](SPEC.md) |
| `system.md` | [DESIGN.md](DESIGN.md) |
| `architecture.md` | [ARCHITECTURE.md](ARCHITECTURE.md) |
| `README.md` | This document |

Editorial adaptations are limited to documentary control, canonical file references, product naming and stage labels, simple punctuation, explicit Markdown hard breaks and the implementation-sequence relocation described above. The archive's candidate choices and executable validation gates remain qualified. Its research citations and integration facts are carried forward as source content, not independently reverified by this import.
