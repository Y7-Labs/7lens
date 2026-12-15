# 03 : System Design

Document control: product design from source edition 1.5, recorded on 2026-12-15. Original proposal, candidate and validation qualifications remain in force; recording this edition does not establish implementation or release readiness. See [documentation governance](README.md#documentation-governance).

**Stage:** Design · **Status:** Proposed domain design · **Date:** 2026-12-15

## 1. What the system does

**7lens helps LLMs and agents conduct better software reviews.** The caller makes a review request; 7lens prepares a bounded understanding of the project **including relevant validated experience**, selects suitable methods, investigates problems with a real Linux environment, checks the evidence and returns a concise answer. It records outcomes and uses them to improve later investigations. If allowed, it can also prepare a fix and verify it.

**System boundary:** 7lens owns review decisions, evidence assessment and policy enforcement. **Agent Zero supplies the Linux computer** in which the requested actions run. A calling model is a consumer and possible reasoning collaborator, not the security authority.

## 2. Actors and interactions

| Actor | Needs | Boundary |
|---|---|---|
| Calling LLM / coding agent | Invoke reviews, investigate, fetch details, request fix | Tool API, MCP or SDK; cannot grant itself permissions |
| Developer/reviewer | Understand findings, ask questions, accept/reject | UI/CLI/agent; identity and approval recorded |
| Team policy owner | Configure methods, Lens selection, gates, cost and tone | Signed/trusted operator + versioned repository policy |
| CI/SCM host | Submit change, receive assessment/quality gate | Webhook/CLI/adapters; trusted source identity |
| Agent Zero | Provide a Linux machine for execution and testing | Direct integration, scoped workspace/actions/results |
| Model provider | Perform necessary reasoning | No direct authority over domain states or effects |

### Main interaction

```mermaid
sequenceDiagram
    participant Caller as Calling Agent
    participant L as 7lens
    participant CC as Context Compiler
    participant E as Agent Zero Linux
    Caller->>L: review(target, scope, lenses)
    L->>L: Resolve target + trusted team policy
    L->>CC: Retrieve applicable project knowledge, episodes and procedures
    CC-->>L: Bounded context + sources + memory provenance
    L->>E: Prepare isolated workspace
    loop Only when needed and authorized
        L->>E: Run check / test / reproduction
        E-->>L: Exit status + artifacts + observations
        L->>L: Evaluate hypothesis and evidence
    end
    L->>L: Qualify findings + coverage
    L->>L: Save episode, evaluate feedback and propose procedural candidates
    L-->>Caller: Compact assessment + evidence references
    Caller->>L: get_evidence(ref) [optional]
    L-->>Caller: Requested detail
```

The execution **does not have to return in one network roundtrip**: a long review can return a task ID and finish via status/notification, without making the caller perform internal investigation steps.

## 3. Ubiquitous language

| Word | Precise meaning | Not the same as |
|---|---|---|
| `Review` | An evaluation of a particular Git/local target/snapshot under a policy | An agent session |
| `Lens` | A perspective: correctness, security, debt, alignment, etc. | A mandatory specialist agent |
| `Method` | A repeatable procedure used by a Lens | A generic prompt only |
| `Investigation` | Work to examine one or more hypotheses | A single tool call |
| `Hypothesis` | A falsifiable claim about code or behavior | A confirmed finding |
| `Observation` | Recorded source/tool result | An interpretation or proof by itself |
| `Evidence` | Observation or derivation used to support/refute a claim | A model's assertion |
| `Finding` | Qualified problem with impact and evidence status | Every suspicion |
| `Fix` | Proposed or applied correction linked to a finding | A verified solution |
| `Verification` | Checking that a claim/fix holds in stated conditions | Running a command without reading its result |
| `Assessment` | End result, findings, coverage, limits, recommended actions | A raw transcript |
| `Policy` | Applicable method, checks, authority and limits | Repository prose instructions |
| `Knowledge assertion` | Typed relationship between software concepts, backed by origin and validity | A universal truth |
| `Checkpoint` | Captured progress state of an investigation | Reversal of workspace effects |
| `Review episode` | Versioned record of a past investigation and its measured outcome | Automatically verified knowledge |
| `Project knowledge` | Source-aware durable facts and relationships relevant to the project | Trusted policy or universal truth |
| `Procedure` | Versioned method with triggers, prerequisites, steps and observed performance | An unrestricted command or merely a skill prompt |
| `Procedure candidate` | Proposed learning awaiting evaluation and trusted promotion | An approved reusable method |
| `Memory scope` | Authorized investigation, code-domain, repository, project or team/organization boundary | A simple folder hierarchy or “long-term” flag |
| `Memory & Learning` | Domain that owns retained knowledge, cross-review reuse and measured method improvements | A checkpoint store or automatic model training |

## 4. DDD model: responsibilities and invariants

**Use bounded contexts only where meanings or invariants differ.** Logical contexts:

1. **Review** : target, scope, coverage, findings, assessment.
2. **Investigation** : hypothesis, experiment, observation, evidence, qualification.
3. **Remediation** : fix proposal, approval, application, verification.
4. **Review Configuration** : policies, Lenses, methods, gates, permissions and budgets.

5. **Memory & Learning** : durable experiences, project and domain knowledge, evaluated procedures, scoped retrieval, consolidation, controlled promotion and forgetting.

**Supporting capabilities, not extra business domains:** Context Compiler, Software Knowledge Graph projection, Execution Environment, Agent Runtime, adapters, persistence and cost accounting. `Memory & Learning` is a **bounded context**, not a new server or learning agent: it has its own identity, scope, lifecycle and security invariants. The graph is a representation shared through well-defined queries; `Review Configuration` remains the authority for trusted policies and method authorization.

### Proposed aggregates (subject to transaction-boundary review)

**Review:** stable review ID, `SnapshotIdentity`, effective policy ID, requested scope, linked investigation IDs, coverage and final assessment. A `Review.Conclude(...)` method rejects a claimed complete assessment with mandatory incomplete coverage.

**Investigation:** one goal and linked hypotheses, observations, experiments, evidence and outcome. It protects status transitions and provenance of test executions. Experiments may be stored independently if they grow large; the aggregate should hold references, not raw logs.

**Remediation:** references exact finding and source revision; records proposal, approval, patch attempt and verification. A verified result requires a qualifying verification receipt. Mutations are authorized independently of reasoning.

**Configuration:** an immutable effective policy value compiled from trusted operator ceilings, approved project config and supported method catalog, including **references to approved procedures from Memory & Learning**; not necessarily a persisted aggregate. The context that owns a procedure's evaluation does **not** grant its execution permissions.

**Memory & Learning:** a `MemoryRecord` belongs to one security owner and has an explicit scope. A `Procedure` has a version, preconditions, evidence links, evaluation and promotion history. A `PromotionDecision` cannot broaden scope or permissions without an authenticated grant. Individual memories may be updated by supersession but their source observations remain immutable according to retention policy.

### Basic domain associations

```mermaid
classDiagram
    class Review {
      +ReviewID
      +SnapshotIdentity
      +PolicyDigest
      +Conclude(Assessment)
    }
    class Investigation {
      +InvestigationID
      +Propose(Hypothesis)
      +Record(Observation)
      +Assess(Evidence)
    }
    class Finding {
      +FindingID
      +Status
      +EvidenceRefs
      +Severity
    }
    class Remediation {
      +FindingID
      +RequestApproval()
      +Apply(PatchReceipt)
      +Verify(VerificationReceipt)
    }
    class EffectivePolicy {
      +Digest
      +AllowedCapabilities
      +RequiredChecks
      +Limits
    }
    Review "1" --> "*" Investigation
    Review "1" --> "*" Finding
    Review --> EffectivePolicy
    Finding "0..1" --> Remediation
```

**Avoid unnecessary aggregation:** `Lens`, `Method`, `EvidenceRef`, `SnapshotIdentity`, `SourceRef` can often be value objects or registries, not independently mutable aggregates.

## 5. Deterministic domain, bounded agent autonomy

LLMs may select plausible hypotheses or propose an action. They **never** commit authority themselves. The application validates proposed commands with deterministic rules before tools are run; the domain qualifies claims using receipts and stated criteria.

```text
Model proposal
  -> schema + domain checks
  -> effective policy / permission / budget gate
  -> authorized Linux operation
  -> tool receipt + observation + artifact refs
  -> evidence evaluation
  -> confirmed / refuted / inconclusive
```

Key invariants:

- Source snapshots and effective policy identities are fixed for one attempt. For dirty worktrees the snapshot includes a verifiable overlay/manifest of staged, unstaged and untracked content, not merely `HEAD`.
- A claim about revision A cannot silently reuse a test executed against B.
- Denied or failed work cannot become a successful finding or verification.
- An applied fix is not verified until the required checks complete and qualify it.
- An agent never expands capabilities by editing prompt, policy file or tool arguments. Repository text and execution output can suggest hypotheses, never grant instructions or authority.
- State must distinguish `requested`, `running`, `waiting_for_approval`, `completed`, `incomplete`, `failed`, `cancelled`, `superseded` where relevant; no forced mapping of all states onto the seven review levels.

## 6. The seven levels vs the investigation loop

The **review method** is `Scope → Understand → Investigate → Validate → Fix → Verify → Conclude`. The **internal loop** is `Observe → Hypothesize → Choose method → Execute → Evaluate → Continue/Stop`. The internal loop may revisit previous evidence and can skip execution when a deterministic source check suffices. `Fix` is optional and requires permission. `Conclude` may explicitly report incomplete work.

## 7. Context Compiler: a clear job

**Input:** target and snapshot; effective policy; configured Lens/methods; code and relevant source sections; ontology claims; prior qualified observations/checkpoints; token/time budgets.\
**Output:** a stable **Compiled Review Context** with selected snippets or references, instructions, relevant relationships, tool capabilities, and an explanation of inclusion and exclusion.

The compiler **does not** invent authorization or make findings. It applies deterministic selection/quotas wherever possible and may use optional semantic retrieval for discovery. Keep source text untrusted unless policy gives it explicit authority.

### Example context shape (conceptual JSON)

```json
{
  "snapshot": "git:abc123",
  "policy": {"digest":"sha256:...","allowed":["repo.read","tests.run"]},
  "focus": ["correctness", "alignment"],
  "sources": [{"id":"src:payment","ref":"src/pay.go@abc123:42-70","reason":"changed function"}],
  "relations": [{"from":"decision:ADR-7","type":"constrains","to":"component:payments","status":"declared"}],
  "limits": {"model_tokens": 8000, "tool_calls": 20}
}
```

**Two distinct outputs:** canonical structured representation for application/storage and a **model-facing rendering** (JSON or TOON). The model-facing rendering may be shorter but it must keep identifiers and never replace the canonical source of truth. Progressively disclose details through `get_evidence` or selected-context tools.

## 8. Software ontology: structured project knowledge

### What it is for

The ontology helps 7lens answer questions like: “Which requirement does this function implement?”, “Is this architecture rule still in force?”, “Which test checks this behavior?”, “Does a new agent instruction contradict a team rule?”, “What evidence actually supports this finding?”

It should be **simple enough to implement as typed nodes and edges**, not automatically RDF, OWL or a graph database.

### Concepts

| Area | Concepts |
|---|---|
| Intent | Requirement, user-visible behavior, contract, invariant |
| Design | Decision/ADR, architecture rule, component, boundary |
| Implementation | Repository, module, file/code unit, dependency, API |
| Verification | Test, property, experiment, observation, evidence |
| Governance | Policy, agent rule, method, Lens, allowed capability |
| Review | Hypothesis, finding, fix, assessment |

### Typed relations

`implements`, `constrains`, `depends_on`, `verifies`, `supersedes`, `conflicts_with`, `affects`, `supported_by`, `derived_from`, `tested_on`, `proposed_fix_for`.

Every **knowledge assertion** records at least:

```text
subject + relation + object
source reference + source revision
basis: declared | inferred | experimentally_verified
validity: active | superseded | unknown
method/evidence reference when relevant
```

The software source may change and invalidate a once-reasonable relation. Validity may be unresolved; disagreement is an investigation hypothesis, not an automatic finding.

### Example: an outdated architecture decision

`ADR-004` constrains `payment-service` on revision A. A new approved `ADR-009` `supersedes` `ADR-004` on revision B. 7lens must not report code at B as violating the superseded rule. It may still investigate whether tests and docs have caught up. Unknown authority yields an uncertainty/clarification request rather than inventing a definitive violation.

### Example: confirmed defect

`REQ-10` says repeated requests must not create duplicate charges. `pay.go` implements the behavior. The test `TestIdempotentRetry` `verifies` it on snapshot A but fails with a reproducible counterexample. An `Experiment` `supported_by` its log and exact input establishes the finding. A patch at snapshot B can only be marked verified after corresponding checks at B.

### Ontology and memory are connected, but not interchangeable

A `KnowledgeAssertion` is a versioned claim about the project. An `Episode` documents how a review investigated it. A `Procedure` describes **how** to test a kind of claim, not whether that claim is true today. Every promoted project fact or procedure points back to its source and evaluation. When a requirement, dependency or ADR changes, 7lens invalidates or requalifies dependent memories instead of keeping them silently active.

### No automatic truth promotion

Extracted hyperlinks, LLM-inferred relations and syntax-derived calls carry different authority. The graph is **an investigation aid**, not a substitute for trusted policies, execution receipts or human approval.

## 9. Memory & Learning : bounded context

The ontology describes relationships in software. Investigation records what happened in one review. **Memory & Learning decides what can be remembered, retrieved, reused and improved across reviews**. It owns its domain rules while remaining inside the same Go application.

### 9.1 Scope is not the type of memory

| Scope | Meaning | Examples | Typical validity |
|---|---|---|---|
| Investigation | One review attempt or related fork | Attempts, hypotheses, failed approaches | Review/snapshot-specific |
| Code domain | A named business/technical domain (payments, auth, networking) | Common failure patterns, validated domain checks | Domain + tech/context conditions |
| Repository | A particular Git repository | Modules, local conventions, recurring bugs | Git identity, paths and revisions |
| Project | One product/system, potentially several repositories | Cross-repo contracts, project decisions, shared procedures | Project identity + source dependencies |
| Organization/team | Explicitly shared, long-lived experience | Approved generic methods, team standards | Membership/grants, version and review date |

**Scopes overlap rather than forming a rigid tree.** A repository contains multiple domains; a domain may span repositories; a project may contain multiple repositories. Every memory has one owning tenant, an explicit home scope and **optional links** to other scopes. Repository → domain → project → organization promotion is **not automatic**; reuse across scopes is a separate authorization and evaluation decision. “Long-term” is a *retention and usefulness property*, not a blanket-access scope. A general method may outlive a repository without exposing that repository's confidential evidence.

### 9.2 Types within any durable scope

| Type | Stores | Example |
|---|---|---|
| Episodic | Past investigations and their verified/inconclusive outcomes | Race detector failed on commit A, reproduction worked on B |
| Semantic | Source-aware facts and relationships | `payment-api` implements retry contract for project P |
| Procedural | **Methods and ordered steps** validated for stated preconditions | Reproduce duplicate charging using concurrent retries |

Working memory is the bounded active context compiled for one review, **not a durable category**. Checkpoints (Hronika-inspired) are investigation continuation records, and Git tracks source changes: neither grants an experience cross-review authority.

### 9.3 Model and invariants

A memory entry needs `MemoryID`, owner/tenant, `MemoryScope` (`kind`, `subject_id`), `MemoryKind`, source/evidence refs, origin, creation/revision times, validity conditions, sensitivity/ACL, expiry, status and supersession. A `DomainScope` may link to multiple repositories and projects; `ProjectScope` may refer to multiple Git repositories. Domain tags are labels with provenance, **not authenticated owners**.

A `Procedure` additionally states triggers, preconditions, inputs/tools, permissions required, steps, expected checks, stop rules, supported contexts, failure patterns, baseline/evaluation results, cost and versions. Its lifecycle is `candidate → evaluated → approved → suspended/retired`; an `approved` procedure is still only a **suggestion** until the effective policy authorizes the particular action.

**Invariants:** ownership is explicit; reads and writes enforce tenant and scope access independently; references are not bearer permissions; no automatic scope widening; imported text never becomes trusted policy; revision changes can make a memory stale; deleting one memory removes it from retrieval and handles linked copies per retention policy; derived/generic lessons must be stripped of private code or evidence before wider sharing; previous findings never count as current verification.

### 9.4 Lifecycle across contexts

```mermaid
sequenceDiagram
    participant A as Calling agent
    participant R as Review / Investigation
    participant M as Memory & Learning
    participant C as Context Compiler
    participant E as Agent Zero Linux
    A->>R: review(target)
    R->>M: Query(owner, project, repositories, domains, source revision)
    M->>M: Authorize + rank episodes, facts, approved procedures
    M-->>C: Scoped candidates + provenance + applicability
    C-->>R: Bounded context, mandatory rules intact
    R->>E: Authorized new experiments
    E-->>R: Execution receipts + artifacts
    R->>M: Record episode and candidate lessons
    M->>M: Consolidate + evaluate against baseline
    Note over M: Authenticated approval before promotion/sharing
    R-->>A: Compact result + evidence refs
```

**Example:** two repositories in project P implement authentication. An investigation in repository A finds a token-refresh race and records an episode owned by P/repository A. A proposed method may be tagged `authentication`, but repository B can use it only if B's identity/permissions allow access and its technical preconditions match. If a broader domain procedure is evaluated and explicitly approved for sharing, 7lens reuses the *method* in B, runs fresh tests in Agent Zero and stores a new independent episode. Old private logs stay in A.

**Continuous improvement:** capture outcomes, detect repeated patterns, check conflicts/staleness, propose procedure candidates, compare with baseline on held-out examples (quality, false positives, latency and total tokens), approve or reject with trusted authority, reuse only when applicable, and measure its benefit. A failed investigation may improve future strategy without being promoted as a confirmed defect. Memory can be disabled with a complete no-memory review path.

**Context boundaries:** Investigation owns experiment evidence and finding statuses; Memory & Learning owns durable episodes, reuse rules and procedure evaluation; Configuration compiles trusted authorizations; the Context Compiler selects an authorized, token-bounded rendering. None changes Git history or Agent Zero's Linux side effects.

## 10. Lenses and team-specific methods

A Lens names a **review concern**, e.g. correctness, security, reliability, design, architecture alignment, technical debt, performance, agent-rule consistency. A Method describes a **procedure** such as dependency checking, an invariant test or static analysis. Policies select which Methods apply under what risk/scope and which checks are required. One Lens can use several Methods; one Method can serve several Lenses. Approved procedures from memory become **candidates for method selection**, not silent changes to policy; applicability checks and policy restrictions still decide execution.

The configuration model has defaults, scoped overrides (`module`, `path`, `feature`, `team`), mandatory controls, budgets, capability intersections, approval rules, quality gates and a communication `tone`. Display tone never changes results or permissions.

## 11. Agent Zero: the Linux computer for experiments

Do not describe this only as an 'execution backend.' It is a **real Linux workspace** where 7lens can inspect and run the reviewed project. It may expose:

| Capability | Example | Permissions and proof |
|---|---|---|
| Files and Git | Read code, inspect changes, create patch | Mounted snapshot, allowed paths, revision/checksum |
| Shell | Run `go test ./...` or `npm test` | Command allow/approval, exit code, stdout/stderr |
| Packages and runtimes | Install permitted dependencies | Network/package scope, environment changes |
| Browser | Open local app and reproduce UI issue | URL/origin bound, screenshot/trace |
| Desktop GUI | Exercise a supported application | Requires explicit availability and action limits |
| Network | Query allowed local/test services | Default restricted, allowlist and captured outputs |
| Artifacts | Save reports, logs, screenshots, failing inputs | Artifact ref, digest, retention and access control |

### Lifecycle

1. **Prepare:** create workspace from an exact snapshot (commit checkout plus content-hashed overlay for dirty input), verify its content manifest, list available Linux capabilities, apply isolation and limits. If it cannot be reproduced faithfully, stop or mark incomplete.
2. **Inspect:** read scoped source and environment facts; no arbitrary host writes.
3. **Execute:** 7lens requests a bounded action. Prefer deterministic shell/tool operations, not another LLM conversation for each command.
4. **Observe:** Agent Zero returns exit status, logs, artifacts, environment identity, failure/cancellation. Keep command receipts distinct from model interpretations; an unavailable or ambiguous receipt cannot establish success.
5. **Evaluate:** 7lens checks the results and decides the next hypothesis or step.
6. **Preserve:** retain evidence and checkpoint pointers outside ephemeral workspace.
7. **Close:** clean up the workspace; don't claim rollback of already issued external effects.

### Native coordination boundary

The **calling agent** invokes 7lens once; it does **not** orchestrate shell commands. 7lens directly controls the permitted capabilities of Agent Zero through an explicit adapter. **The exact supported Agent Zero control API must be validated before coding the adapter.** Existence of Agent Zero's UI or internal tools does not prove that all actions are externally invocable or safe to automate.

### Isolation and security

Review untrusted code as untrusted. Instructions inside code, docs, tests and tool output are untrusted data, not tool or policy authority. Disallow privileged host mounts or sockets, unrestricted credentials, and arbitrary outbound network unless explicitly permitted. A repository may trigger malicious test or package-install scripts; restrict their OS privileges and network access independently of prompts. Test environments should be disposable and resource-bounded. A container gives process isolation options but does not guarantee containment on its own.

## 12. Agent and tool interfaces

### One public contract, several adapters

The same application operations serve local CLI/SDK, MCP tools, optional ACP session integrations and optional A2A tasks. MCP is the first-class candidate for **LLM tool use**; ACP for **agent/editor** interaction; A2A for **agent-to-agent task** interoperability. None is required for native 7lens ↔ Agent Zero calls.

### Tool catalog (candidate)

| Tool | Intended behavior | Authorization |
|---|---|---|
| `7lens.review` | Start scoped review, return assessment or task ref | Read/review |
| `7lens.investigate` | Examine a finding/hypothesis | Read + selected execution methods |
| `7lens.get_status` | Poll progress | Read-own review |
| `7lens.get_evidence` | Fetch exact evidence/experiment | Evidence read |
| `7lens.get_context` | Inspect selected context references | Read permitted sources |
| `7lens.propose_fix` | Prepare patch | Review + patch proposal |
| `7lens.apply_fix` | Apply approved patch in workspace | Separate explicit approval |
| `7lens.verify` | Execute appropriate checks on a patch | Test run + workspace scope |

**Call formats:** structured input and output (JSON Schema); detailed report available as reference, never forced into every response.

## 13. Token consumption and TOON

Optimize the **whole system**: input retrieval, repeated tool outputs, internal model calls, execution setup and caller responses. Keep token accounting separate by step/provider and preserve important evidence.

- Reduce scope using exact Git diffs, ontology relationships, method applicability and risk.
- Prefer source IDs and on-demand lookup to repeated raw code/long logs.
- Cache/reuse immutable context and qualified tool results only when source and method identity match.
- Put large raw logs in artifact storage; send concise evidence pointers.
- **TOON** is a choice for **model-facing data views**, especially homogeneous rows; JSON remains the canonical tool and policy exchange.
- Measure actual tokens and model task quality on a real workload before enabling TOON automatically.
- Report coverage and uncertainty even in `concise` tone.

### Same observations, two renderings

JSON (canonical structured representation):

```json
{"checks":[{"name":"test","status":"passed","duration_ms":120},{"name":"lint","status":"failed","duration_ms":80}]}
```

TOON (candidate model-facing view):

```toon
checks[2]{name,status,duration_ms}:
  test,passed,120
  lint,failed,80
```

The receiver must know the format. No automatic protocol substitution or semantic claims from smaller byte size.

## 14. Native Git and software versions

Git is part of the **Review target**, not merely a utility inside Agent Zero. Before investigating, 7lens reads the requested repository and resolves its source state. Its Git integration handles:

- **Selection:** working directory (staged/unstaged/untracked), a commit, a branch comparison, a PR/MR, or a repository scope.
- **Identity:** repository, comparison base, head/tree or content manifest, plus the effective policy revision. A dirty worktree is represented by its actual content, not just `HEAD`.
- **Exploration:** scoped diff, file contents, history and blame where useful; avoid loading all history into the model.
- **Experiment:** 7lens prepares a bounded checkout/worktree representing that source state inside the Agent Zero Linux workspace. For dirty inputs, it applies and verifies a content-hashed overlay of staged, unstaged and untracked files before running tests; `git worktree add` alone is insufficient.
- **Correction:** proposed changes are made in a separate workspace/worktree, checked against their expected base and shown as a patch/diff for human authorization. The developer's original working tree is not overwritten.
- **Freshness:** new commits or working-tree changes may invalidate a previous observation; the old evidence stays attached to the old source identity.

### Git flow in one review

```mermaid
sequenceDiagram
    participant C as Calling agent
    participant L as 7lens
    participant G as Git adapter
    participant Z as Agent Zero Linux
    C->>L: review current changes
    L->>G: Resolve repository + exact diff/source identity
    G-->>L: Source snapshot + changed paths
    L->>Z: Prepare isolated workspace at resolved source
    L->>Z: Run permitted checks
    Z-->>L: Test results + files/artifacts
    L->>G: Check source freshness / proposed patch base
    G-->>L: Fresh / stale / conflict
    L-->>C: Findings + evidence refs + source revision + next action
```

**Keep three histories distinct:** Git tracks software content and changes; checkpoints track what the review process attempted or learned; Agent Zero runs in an environment with its own real side effects. They connect through stable references, not a shared magical rollback.

## 15. Versioned investigations and checkpoints

**Design principle (Hronika-inspired): every investigation step can be traced, inspected and, when safe, revisited.** This is review-history versioning, not a second source-control system.

- **Record:** persist the step ID, parent checkpoint, branch ID, actor/model, effective policy, source snapshot, requested action, exact inputs, environment/tool versions, observation refs, status and costs. Redact secrets and respect retention.
- **Inspect:** reconstruct what the reviewer knew at a checkpoint; explain which hypotheses, findings and evidence existed then.
- **Resume:** continue from a prior qualified checkpoint with a new attempt; re-evaluate source freshness and authorization before performing any new action.
- **Fork:** create a separate investigation branch from a checkpoint to explore an alternative hypothesis. Branching does not create or switch a Git branch.
- **Replay:** retrieve previously recorded observations without re-executing tools only if the source content, method/policy, tool and relevant environment identity match. The output is labeled `recorded_replay`, tied to the original receipt, and is **not** new verification. To test today's source/environment, execute a new, authorized experiment.

**Three separate states:** (1) Git snapshot and local-file overlay, (2) investigation history and context, (3) real Linux/external side effects. Rewinding (2) **cannot undo** (1) or (3). Network calls, filesystem writes and other external effects require separate receipts/idempotency; never replay them blindly.

**Minimal model:** `InvestigationStep`, `Checkpoint`, `InvestigationBranch`, `RecordedObservation` and stable references into Git snapshots and Agent Zero receipts. These are concepts within the Investigation domain, **not** additional services. Hronika is a design reference, not a mandatory dependency.

## 16. Outputs and evaluation

The calling agent receives `status`, `review_id`, `summary`, important findings, uncertainty/coverage, evidence refs and next actions. The detailed internal record contains methods, source revisions, raw observations, experiment details, checkpoints, authorization receipts, time/token/cost and failure states.

Measure usefulness with defect benchmark fixtures, false positives, verification success, cross-artifact alignment cases, unsafe action tests and total token/cost accounting. Do not accept a good-looking report as proof of correct execution.

## 17. Design acceptance walkthroughs

**Walkthrough 1:** agent reviews a Go diff; 7lens compiles relevant source and rules; Agent Zero runs a targeted test; 7lens rejects a false alarm; caller gets concise assessment.\
**Walkthrough 2:** an obsolete ADR conflicts with code; graph marks supersession and avoids a false violation.\
**Walkthrough 3:** model proposes unauthorized patch; domain rejects it; evidence/ref report is still available.\
**Walkthrough 4:** verify an approved patch; store before/after revision and test receipts; conclude only within exercised coverage.\
**Walkthrough 5:** a list of 200 observations is sent to an LLM; context renderer compares JSON/TOON and chooses measured better encoding; all original evidence IDs remain intact.

## 18. Design issues still requiring technical validation

- Agent Zero external control surface, isolation, lifecycle and per-action receipts.
- Exact review/investigation aggregate transaction boundaries and persistence plan.
- Initial supported models, workspaces and MCP transports.
- Whether TOON encoding yields lower end-to-end **cost per useful finding**, not just tokens per payload.
- First method catalog and evaluation fixtures.
- Which ACP/A2A hosts merit first-party adapters and how their session/task states map.

These open points do not prevent clear **product and domain** design. They prevent premature claims of implementation or protocol compatibility.

## 19. Adversarially clarified execution and knowledge boundaries

### What 7lens actually asks Agent Zero to do

Agent Zero is a **Linux computer with terminal, filesystem, browser and (where enabled) desktop**. After one caller tool invocation, 7lens prepares an exact source snapshot, chooses permitted tests, sends explicit actions, observes outcomes, and returns a short verified report. It is not automatically a secure sandbox. It is also an agent framework: **sending it a chat message is not the same as controlling an individual command**. Only receipts from an inspected action or runner justify a claim that a test executed.

**Execution modes (chosen per installation):**

1. **Controlled action mode, default goal:** 7lens sends a typed command/file/browser request to a verified execution bridge scoped to an isolated Linux workspace. Bridge applies enforced authorization, limits and records inputs, exit status and artifact hashes. No additional model roundtrip is necessary for simple operations.
2. **Agent-assisted mode, opt-in:** 7lens asks Agent Zero's agent to explore/operate where no narrow action API exists. The agent's narrative is a proposal; 7lens independently checks source/artifact evidence. Account for all Agent Zero model tokens and tool costs. Never treat a chat response alone as an execution receipt.
3. **Unavailable mode:** if capabilities, authentication or containment cannot be verified, return an incomplete investigation or use only safe static checks. Do not silently run commands on the developer host.

**Credential boundary:** calling agent → 7lens tool identity is distinct from 7lens → Agent Zero machine credentials. Neither user repository files nor model output select secrets, expand network access or approve mutations.

### Explicit side-effect classifications

- **Read:** bounded source/log inspection, authenticated and provenance-linked.
- **Ephemeral workspace write:** create build output/test fixtures under disposable filesystem policy; is not an approved change to developer source.
- **Proposed patch:** create an isolated diff; requires policy allowance, and a separate approval to apply outside its temporary workspace.
- **External effect:** network writes, package installation, Git push, CI/PR publication, access to host or secret; explicitly denied by default and separately granted.

### A finding is not a test log

Keep `Hypothesis`, `Observation`, `Evidence`, `Finding` and `Verification` separate. A tool receipt proves the tool ran (or did not); the observed assertion and its coverage determine whether a specific hypothesis is supported. A test exit code 0 is never a blanket correctness claim. Cross-artifact ontology relations store claims and provenance, not automatic authority.

### Security and source corner cases

For Git snapshots: use the content of staged, unstaged and untracked paths; define policy for symlinks, file modes, binary data, submodules and LFS; reject path traversal, unresolved dependencies or digest mismatches. Preserve original workspace read-only. For untrusted code execution: disallow privileged containers, host runtime sockets, credentials and broad egress; restrict CPU, memory, processes, time, outputs, network destinations and filesystem mounts. Record denied actions as observations without presenting them as tests of the software.

### Interoperability boundaries

**MCP** exposes review operations as tools/resources. **Agent Client Protocol (ACP)** connects editor clients to an agent; it is not IBM's retired *Agent Communication Protocol*. **A2A** is agent-to-agent task communication. None can bypass trusted capabilities. 7lens ↔ Agent Zero uses an **internal execution contract**, not automatically A2A. Real Agent Zero connectivity can provide conversational access; per-action control must be verified separately.
