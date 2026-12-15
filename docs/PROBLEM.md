# 01 : Product Requirements Document (PRD)

Document control: product design from source edition 1.5, recorded on 2026-12-15. Original proposal, candidate and validation qualifications remain in force; recording this edition does not establish implementation or release readiness. See [documentation governance](README.md#documentation-governance).

**Stage:** Frame · **Status:** Proposed product baseline · **Date:** 2026-12-15

## 1. Product

**7lens helps LLMs and agents conduct better software reviews.**

7lens is a **research-driven software review framework** used by existing LLMs and coding agents. Rather than only commenting on a change, it helps them understand a software system, investigate suspected defects or debt, verify claims with evidence and:when explicitly allowed:propose and check corrections.

The calling agent makes a **high-level tool call**. 7lens handles the review and works **directly with Agent Zero**, which provides a Linux computer for inspecting code, running commands, reproducing behavior, testing and inspecting applications. The calling agent receives a short assessment and references to detailed evidence instead of every intermediate log.

**Why it is different:** (1) research-informed methods, (2) findings backed by project-specific evidence, (3) team-specific policies and methods, (4) actual experimentation in a Linux environment, (5) traceable version-aware conclusions, (6) **learning from validated experience across reviews**, (7) resource-aware communication.

## 2. People and problems

**Primary users:** engineers using LLMs/coding agents; individual maintainers; teams with their own conventions; reviewers and code owners; maintainers of CI and engineering policies.

**Problems to solve:** plausible but false bug reports; weak repository and architecture understanding; expensive repeated model interactions; unverified fixes; stale documentation or contradictory agent rules; lack of repeatable team standards; poor provenance when agent sessions restart; the same failures are investigated from scratch; lessons from accepted/refuted findings and successful experiments are lost; ineffective methods continue to waste time and tokens.

**Job to be done:** “Using my existing model or coding agent, review this change or area of the project according to our rules; find the problems worth fixing, demonstrate why, help verify the fix, and tell me what matters. Next time, reuse what worked, avoid what failed, and show why.”

## 3. Product behavior and user journeys

### A. Review a change

The agent calls `7lens.review` on a repository or diff. 7lens resolves the project policy, selects relevant project knowledge and previously validated procedures, inspects the relevant code and artifacts, chooses appropriate methods, runs permitted checks in its Linux environment, and returns qualified findings. The result records which prior knowledge was reused and whether it was useful. No fix is required.

### B. Prove or refute a suspected issue

The caller names a concern or selects a finding. 7lens forms a testable hypothesis, gathers evidence, runs a bounded experiment if possible, and reports `confirmed`, `refuted`, or `inconclusive`, with source and runtime references.

### C. Review debt and design alignment

7lens checks whether requirements, design decisions, architecture, code, tests, documentation and agent instructions agree **for the relevant revision**. It does not assume docs always win: a superseded rule may be the problem, or the deviation may be approved.

### D. Correct with permission

7lens proposes a small patch, seeks the authority required by team policy, applies it **only in the approved workspace**, reruns relevant checks and reports the result. It does not automatically merge or deploy.

### E. Work natively with Git

7lens recognizes the working tree, staged changes, commits, branches, worktrees and PR/MR comparisons directly. A review is tied to the **exact content** examined, including uncommitted changes. When a new commit changes the target, 7lens detects that its previous conclusions concern an older version. Approved fixes are prepared in an isolated working tree and shown as a diff; 7lens never commits, pushes or merges on its own by default.

### F. Continue an investigation

A review keeps a navigable history of investigation steps, inspired by Hronika. A developer can inspect earlier hypotheses, tool calls, observations and context; resume from a qualified checkpoint; or fork an investigation to test another hypothesis without losing the original. Recorded steps may be replayed **only** when their inputs and execution conditions match. Rewind changes the investigation context, **never** Git history, workspace files, external systems or other real side effects. Replay does not imply re-running dangerous commands.

### G. Learn between reviews

A review is not isolated from the project's history. **Before** investigating, 7lens selects relevant previous experiences, current project knowledge and trusted, evaluated procedures. **During** the review it records which procedures were tried, what happened and their actual cost. **After** the review it saves an evidence-linked episode and may propose a better procedure for evaluation and approval. Future reviews can reuse an approved procedure, then measure whether it helped.

Teams can inspect, correct, disable, export and delete retained knowledge within their authorized domain/repository/project scopes. Old tests do not prove a new finding; a learned procedure never grants permissions. Memory can be turned off without preventing a review.

### H. Memory by investigation, domain, repository and project

7lens should remember **where** a lesson applies. A previous investigation is retained with its repository and exact software revision; recurring problems can be associated with a code domain (payments, authentication, networking), while a project can combine knowledge from several repositories. Teams can explicitly share validated general methods across projects, but private code, logs and findings stay protected. “Long-term” means useful across sessions and revisions, **not** accessible to everyone.

For example, a concurrency test learned in one payment service may be proposed when reviewing another service. 7lens checks whether the new repository actually uses similar patterns, then runs a new test. The first finding is never copied as if it were a new defect. Users can inspect why a memory was recalled, where it originated and who may reuse it.

### I. Review improvement over time

7lens compares proposed procedure changes with a baseline using representative review cases, including regressions, false positives, misses, runtime and total model cost. It promotes a method only under trusted team policy or human approval, records the old version and supports rollback. **Improvement is an evaluated outcome, not self-declared learning.**

## 4. Seven levels

1. **Scope** : identify what to review, where, and under which rules.
2. **Understand** : understand the code, behavior and relevant project context.
3. **Investigate** : look for defects, debt and inconsistencies; form hypotheses.
4. **Validate** : test hypotheses and classify evidence.
5. **Fix** : propose or apply an authorized correction if requested.
6. **Verify** : test the correction and check regressions.
7. **Conclude** : report findings, coverage, uncertainty and next actions.

These are seven **levels of review**, not seven agents, seven services or seven compulsory LLM calls. They may loop, stop early, or skip optional fixing.

## 5. Core capabilities

| Capability | What the user gets | Priority |
|---|---|---|
| Agent-native review tool | One clear request from an existing agent | First release |
| Evidence-driven investigation | Fewer unsupported claims, inspectable demonstrations | First release |
| Direct Linux environment | Real commands/tests/browser checks via Agent Zero | First release target; integration feasibility gate |
| Team configuration | Different methods, rules, risks, permissions and tone | First release |
| Context Compiler | Relevant context without entire repo dumps | First release |
| Long-term learning loop | Before/during/after each review: retrieve validated knowledge, record results, consolidate experiences, evaluate reusable procedures and track improvement | First release: bounded local memory and review feedback; later automated candidate evaluation with trusted promotion |
| Review knowledge / ontology | Links between requirements, design, code, rules, tests and evidence | First release minimal subset |
| Tool/output formats | JSON for tools, TOON candidate for model-facing repeated data | First release evaluation |
| Findings and compact reports | Actionable results with evidence refs and explicit unknowns | First release |
| Controlled fix and verification | Change is tested, authorized and traceable | Initial release if feasible; otherwise next increment |
| Native Git integration | Diffs, revisions, worktrees, changed files, source freshness and safe patch review | First release |
| Versioned investigations | Inspect history and resume first; fork and safe recorded replay as explicit capabilities, Hronika-inspired | Incremental |
| Agent integration adapters | MCP + CLI/SDK; ACP/A2A where justified | MCP first, others optional |
| Multi-provider model support | Works with varied LLM/agent clients | Progressive |

## 6. Configurability

Teams can define: rules by repository/module/feature; active Lenses; research-informed methods; required checks; impact/risk thresholds; model/resource budgets; allowed execution capabilities; approval rules; quality gates; report tone and detail level. A solo engineer can use sensible defaults.

Project-provided settings cannot grant access to host resources or exceed the trusted operator's permissions or budgets. Each review records the exact effective configuration and why the relevant rules applied.

## 7. Experience principles

**Straightforward:** one call, concise defaults, actionable results, no terminology inflation.\
**Evidence first:** say what is observed, inferred or still unknown.\
**Controlled:** deterministic policies guard probabilistic agents.\
**Efficient:** reuse relevant lessons rather than rediscover them; measure retrieval overhead, quality and **all** LLM costs, including internal Agent Zero model calls if used.\
**Adaptable:** new teams and methods should not require a new orchestrator.\
**Interoperable:** MCP, portable skills and suitable adapters, without binding the domain to one protocol.\
**Accountable:** source identity, tool outputs, decisions and verification remain inspectable.

## 8. Success and product evaluation

Evaluate quality (precision/recall on curated issues, verified useful findings), safety (unauthorized action rate, stale-source prevention), efficiency (end-to-end model/tool cost, token counts, wasted context), developer value (time to verify a finding, acceptance rate), and reproducibility (successful reruns and evidence traceability). Compare to a non-agentic baseline and/or plain LLM reviewer; compare memory-off, episodes-only and evaluated-procedure modes on repeated and changed-source tasks. Track stale-memory harm, procedure reuse and regressions. No marketing improvement percentages before experiments.

## 9. Scope and non-goals

**In scope:** review software changes and bounded codebases, evidence and experiment-based checks, cross-artifact alignment and debt, optional correction, Linux execution, configuration and agent-friendly interfaces.

**Not in scope:** uncontrolled online self-training, automatic changes to trusted methods without evaluation/approval, an operating system for agents, generic task/mission orchestration, universal correctness certification, unrestricted autonomous code edits, automatic merging/deployment, mandatory cloud services, a replacement Git/CI platform, mandatory knowledge-graph database, or seven-agent orchestration.

**Agent Zero** is an integrated execution capability, not the product's business domain. **TOON** is a format optimization, not a new source of truth.

## 10. Product acceptance examples

- A standard change yields no findings and a clear statement of checks performed and limits.
- A logic defect is reproduced with a test and an exact source revision.
- A suspected bug is refuted and not published as confirmed.
- Two teams configure distinct checks for the same change; effective policies explain why.
- An outdated architectural decision is not mistakenly treated as authoritative.
- A user declines a fix: no patch is applied, but the finding remains available.
- A running experiment exceeds a deadline or is cancelled: result is incomplete, not claimed successful.
- An agent sees a concise answer and can fetch complete evidence on demand.
- A TOON view is enabled only for compatible data and verified without information loss.
- A repeated defect on a later commit retrieves an earlier confirmed reproduction recipe, but reruns it on the **current** source before claiming confirmation.
- An unsuccessful method is not silently repeated; 7lens presents its recorded failure conditions and proposes an alternative.
- A malicious README cannot insert a trusted procedure or leak another team’s memory; users can revoke/delete memories.

## Product safety promise and execution truth

7lens should **not** say "we ran the test" unless a real action receipt and source snapshot back that statement. The agent may explore with its own model, but that conversation is not independent test evidence. Users can see which claims were reproduced, which were inferred, and which remain untested, and can request full details under authorization. Before any external publication or source modification, the responsible user/team must grant explicit permission outside the model's prose.

The Agent Zero Linux workspace is a concrete capability, not a claim of automatic security; unsupported operations return a clear limitation rather than forcing host execution.

## 11. Decisions still open

Initial memory retention and promotion thresholds, memory migration/backup and deletion behavior; exact Agent Zero callable API and isolation controls; first supported calling-agent hosts and MCP transport; scope of auto-generated evidence; precise token-budget heuristics and TOON selection threshold; initial research-method catalog; versioned checkpoint capabilities; first fix approval UX. These are **design tasks**, not assumptions that the product already implements them.
