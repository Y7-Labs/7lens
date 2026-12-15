# 00 : Research: evidence, methods and technical choices

Document control: product design from source edition 1.5, recorded on 2026-12-15. Original proposal, candidate and validation qualifications remain in force; recording this edition does not establish implementation or release readiness. See [documentation governance](README.md#documentation-governance).

**Stage:** Research (continuous) · **Status:** Proposed research program · **Date:** 2026-12-15

## Research question

How can a software-review framework help existing LLMs and agents **find meaningful problems, prove or refute them, safely fix them, and explain the results**, while **learning better review methods from validated outcomes over time**, with less repetition and controlled total cost?

The product's scientific approach must improve its *methods*, not make its positioning academic. A research paper supports a method's rationale; it does **not** prove a particular finding.

## Investigation methods

| Method | Use when | What counts as evidence | Limits |
|---|---|---|---|
| Static analysis and code reasoning | Identifying likely defects or structural risks | Source, rule, path, and justified conclusion | Interpretation alone can be wrong |
| Invariants and contract checks | Behavior must satisfy a property | Explicit property and violating trace or proof under assumptions | Property might be incomplete |
| Targeted unit/integration tests | Reproducing a suspected behavior | Exact source revision, command, exit state and outputs | Test only covers exercised conditions |
| Property-based testing | Checking a property over many inputs | Generator, seed, counterexample, shrink result | Generator coverage is limited |
| Fuzzing | Unexpected or adversarial inputs | Seed/corpus, input, harness and failure | Not exhaustive |
| Differential/metamorphic checks | Comparative behavior or transformation should preserve properties | Inputs, baseline, transformation, results | Requires meaningful oracle/metamorphic relation |
| Dependency and architecture analysis | Technical debt, drift, coupling and layering | Versioned dependency/decision relations | A reported divergence may be intentional |
| Regression verification | After a proposed or applied fix | Before/after run against identified revisions | Does not establish absence of other bugs |

Research methods are **selectable by Lens and team policy**, not mandatory steps for each request. Their outcomes also become measurable inputs to later procedure evaluations, without promoting raw model reasoning to evidence.

## Testable hypotheses

| ID | Hypothesis | Comparison | Measurement |
|---|---|---|---|
| H1 | Evidence-producing checks improve finding precision | Reviewer text only vs tools/tests | Precision, recall, cost, inconclusive rate |
| H2 | Source-aware ontology improves artifact-alignment review | Retrieval only vs typed versioned relations | Correct drift findings, false conflicts |
| H3 | TOON reduces prompt costs for suitable data | JSON, compact JSON, TOON on same payload/model | Input tokens, decode accuracy, end-task quality |
| H4 | Direct 7lens ↔ Agent Zero execution reduces caller context noise | Caller controls every step vs 7lens coordinates | Caller tokens, **total** tokens, latency, correctness |
| H5 | Domain-enforced operations improve safety | Raw agent actions vs validated commands | Policy bypass attempts, invalid transitions |
| H6 | Checkpoints reduce repeated work | Restart/re-run vs qualified continuation | Reused work, time, correctness of side-effect handling |
| H7 | Team-configurable methods improve relevance | Generic review vs domain-specific methods | Useful findings, developer acceptance, runtime cost |
| H8 | Evidence-grounded procedural memory improves later reviews | No memory vs raw history vs validated reusable recipes | Finding precision/recall, time-to-reproduce, tokens, method success, regressions |
| H9 | Scoped long-term semantic/episodic memory reduces redundant investigations | Cold review vs bounded, relevance-scored memory retrieval | Correct reuse, stale reuse, leakage incidents, token and time budgets |

## Long-term and procedural memory : research decision

7lens must learn from **verified review experience**, not merely remember chat. Compare working (active context), episodic (past runs and outcomes), semantic (durable versioned facts) and procedural (reusable, evaluated techniques) memory. **A checkpoint** helps continue one run; **procedural memory** helps choose better methods in future runs. The distinction and need for attribution/consolidation are discussed in current surveys and empirical work: https://arxiv.org/abs/2602.06052 ; https://arxiv.org/abs/2606.23127 ; https://www.mdpi.com/1999-4893/19/7/607 . These sources motivate research directions, not claims that 7lens already improves itself.

Research protocol: compare (A) no memory, (B) retrieved previous episodes, (C) evidence-filtered episodes plus evaluated procedures, across repeated and changed-source review tasks. Track precision/recall, reproducibility, stale-memory errors, permissions, cross-team leakage, method improvement and **total** tokens/cost. Test adversarial memory poisoning and selective forgetting. Promotion must be reversible and benchmarked against held-out examples; avoid learning the wrong lesson from a false positive or from an untrusted repository instruction.

**Definition of demonstrated improvement:** a candidate method meets a specified primary quality metric on held-out review cases, has no unacceptable safety regression, and reports precision, recall, false-positive rate, runtime and total token/cost trade-offs. Repeating one successful test is not sufficient. Run changed-source cases to detect stale-memory contamination. If evidence is insufficient, retain the procedure as `candidate` or `rejected`, not `approved`.

**Sources of learning:** source snapshots and experiments supply observations; developer dispositions and independently checked outcomes label them; policy owners authorize procedure promotion. Feedback may be noisy or wrong and must retain its source and uncertainty. No unsupervised promotion from a model summary or an untrusted `SKILL.md`.

**Knowledge decay:** on changed revisions, dependency updates, superseded ADRs or changed team policy, re-evaluate applicability. Retrieval must surface conflicting lessons and permit abstention; older memories must never be used to claim current verification.

### Memory scope and transfer hypotheses

The system must distinguish **what a memory is** (episodic, semantic, procedural) from **where it applies** (investigation, domain, repository, project, organization/team). Repositories and domains have many-to-many relationships, and project identity cannot be guessed from repository labels. The research question is whether transferring a validated procedure between repositories improves new-review quality without increasing false positives, leakage or total cost.

Test separately: same repository/new revision; same domain/different repository in one project; different project/explicit sharing; unrelated domain; stale dependency; revoked access. Compare local-only memory to scoped retrieval and evaluated cross-scope procedures. Report *transfer precision*, safety violations, reproducibility and total token+execution cost. Never treat similarity or a previous confirmed finding as proof of a new defect. Wider procedures require new evaluation and authorized promotion.

## TOON : researched format decision

**TOON = Token-Oriented Object Notation.** It is a text representation of the **JSON data model**, with indentation and a tabular form for arrays of similarly shaped objects. The official specification defines strict decoding/encoding and canonical representations. It can reduce repeated property names in large homogeneous collections. Sources: https://github.com/toon-format/spec/blob/main/SPEC.md and https://github.com/toon-format/toon.

**Where TOON is a candidate:** lists of changed files, observations, graph relations, repeated test summaries and bounded evidence manifests sent **to a model**. Example:

```toon
findings[2]{id,severity,status,source}:
  F-1,high,confirmed,src/pay.go:43
  F-2,medium,inconclusive,src/ledger.go:91
```

**Where TOON is not the default:** tool invocation schemas, MCP `structuredContent`, signing/hashing payloads, database persistence, nested/heterogeneous evidence, arbitrary traces, executable commands, or third-party wire protocols. Use typed JSON at those boundaries; optionally encode a **separate model-facing view** in TOON.

**Evaluation rule:** for each eligible payload, measure `tokens(JSON)`, `tokens(compact JSON)`, `tokens(TOON)`, roundtrip integrity, model comprehension and task quality. Reject TOON when savings are negligible or accuracy/recoverability declines. Keep exact evidence outside the compressed model view, reference it by stable ID. **Do not claim a fixed percentage saving**: benchmarks depend on shape, tokenizer and model. Source notes: https://github.com/toon-format/toon/blob/main/docs/reference/efficiency-formalization.md.

## Agent Zero : what is actually required

Agent Zero is the **Linux work environment** 7lens intends to use for source checkout, file inspection, terminal commands, tests, browser checks and:when available and permitted:desktop applications. Its published distribution includes Docker-based usage, local/host connection options, browser and desktop features. See https://github.com/agent0ai/agent-zero and https://www.agent-zero.ai/p/docs/get-started/.

**Open technical verification:** distinguish Agent Zero's user-facing agent capabilities from an **externally callable control API** that can (a) create bounded workspaces, (b) execute a precise permitted action, (c) stream/capture result and artifacts, (d) cancel and clean up, (e) report failure accurately. Do not invent these endpoints. If native API coverage is insufficient, a minimal trusted bridge or adapter must be designed and justified; do not give an uncontrolled Agent Zero agent unrestricted commands just to simplify integration.

## Adapter/protocol research

- **MCP:** model/agent → 7lens tools and resources; JSON Schema, structured results, access control. https://modelcontextprotocol.io/
- **ACP (Agent Client Protocol):** editor/client ↔ agent session experience. Optional adapter; not another runtime. https://agentclientprotocol.com/
- **A2A (Agent2Agent):** interoperability with remote agents/task delegation. Optional external adapter, not required for Agent Zero native integration. https://a2a-protocol.org/latest/specification/
- **Agent Skills:** portable procedural instructions/methods for agents. https://agentskills.io/
- **SARIF:** optional CI/analysis export. https://sarifweb.azurewebsites.net/
- **Hronika:** reference for checkpointed agent history, inspection, rewind, branching and recorded replay; assess the semantics and Go SDK before adopting any dependency. A context rewind is not an undo of real-world effects. https://www.hronika.io/ and https://github.com/jigjoy-ai/hronika
- **DDD:** behavior, bounded contexts and ubiquitous language, not arbitrary module proliferation. https://martinfowler.com/bliki/BoundedContext.html

**ACP terminology:** here it always means **Agent Client Protocol** for editors, not IBM's historical Agent Communication Protocol.

## Research evidence protocol

Every scientific/technical method proposed for adoption has: source and version, targeted failure mode, assumptions, domain applicability, experiment/fixture, baseline, results, reproducibility information, limits, and decision (`adopt`, `experiment`, `reject`).

Never translate model confidence directly into a scientific proof. Distinguish observed output, test result, source-backed inference, formal proof (with explicit assumptions), and human decision.

## Adversarial verification and primary-source notes (2026-12-15)

| Topic | Grounded technical observation | Decision and test | Source |
|---|---|---|---|
| Agent Zero | Real Linux workspace plus browser/desktop; built-in Agent Zero Time Travel tracks workspace files, not Git/external effects | Treat as Linux provider, not a proof of isolated command API; validate capability discovery and guarded shell run | [Official README](https://github.com/agent0ai/agent-zero) |
| Agent Zero connector | `a0-connector` documents discovery, chat/message/stream lifecycle and host-side remote execution callbacks | Do not confuse Agent Zero-initiated host execution with 7lens-initiated sandbox execution | [Connector architecture](https://github.com/agent0ai/a0-connector/blob/main/docs/architecture.md) |
| Agent Zero A2A | Conversational agent coordination; tokens can confer broad access | Only opt-in for agent-assisted exploration; not a substitute for narrow execution authority | [A2A setup](https://github.com/agent0ai/agent-zero/blob/main/docs/guides/a2a-setup.md) |
| MCP / ACP / A2A | Different boundaries: tools / editor-agent / agent-agent | Separate adapters with common policy tests; ACP means **Agent Client Protocol**, not older IBM Agent Communication Protocol | [MCP](https://modelcontextprotocol.io/), [ACP](https://agentclientprotocol.com/), [A2A](https://a2a-protocol.org/) |
| TOON | Official spec describes JSON data model and tabular records; working draft, version-sensitive | Conformance test of exact spec version, escaping/roundtrips and model quality against compact JSON | [TOON spec](https://github.com/toon-format/spec/blob/main/SPEC.md) |
| Hronika | Cloud API/SDK for checkpointed agent interactions exists as a possible integration; not equivalent to reverting external side effects | Implement local first, optional SDK adapter after privacy/API review and no mandatory hosted dependency | [Go SDK](https://pkg.go.dev/github.com/jigjoy-ai/hronika/sdks/go) |

**Threat-driven experiments:** malicious symlink/path traversal; dependency scripts requesting egress; prompt injection in README and tool logs; crash after externally visible effect; stale dirty snapshot; two concurrent callers; untrusted approval string; missing browser; malicious artifact URL; TOON records with delimiters/Unicode. Publish the observed results, not intended safeguards, before claiming safety.
