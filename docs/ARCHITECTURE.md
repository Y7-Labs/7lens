# 04 : Software Architecture

Document control: product design from source edition 1.5, recorded on 2026-12-15. Original proposal, candidate and validation qualifications remain in force; recording this edition does not establish implementation or release readiness. See [documentation governance](README.md#documentation-governance).

**Stage:** Design · **Status:** Proposed greenfield architecture · **Date:** 2026-12-15

## 1. Architecture in one paragraph

Build 7lens as a **modular Go application** with a DDD core, an application layer that coordinates reviews, and adapters for tool clients, version control, storage, models and the **Agent Zero Linux environment**. It should work locally first and support remote/team deployment later without requiring a new orchestration platform. The system handles one high-level review request, performs controlled investigation and testing, retains verified experience for later reviews, evaluates procedural improvements, and returns compact, evidence-linked results.

**This is a greenfield design**. No existing 7review modules are assumed mandatory. Reuse is a later engineering decision based on fit, licensing and behavior.

## 2. Component view

```mermaid
flowchart TB
    C[Calling LLM / Agent / Developer]
    P[CLI / SDK / MCP adapters]
    O[Optional ACP / A2A adapters]
    A[7lens Application: Review Coordination]
    D[DDD Core: Review / Investigation / Remediation / Policy]
    X[Context Compiler + Ontology]
    M[Memory & Learning: scoped episodes, knowledge, procedures]
    R[Model and Method Runtime]
    G[Native Git Adapter]
    E[Execution Environment Adapter]
    Z[Agent Zero: Linux Workspace]
    S[(State, Evidence, Artifacts)]
    C --> P
    C -.-> O
    P --> A
    O --> A
    A --> D
    A --> X
    A <--> M
    X -->|scoped retrieval| M
    A --> R
    A --> G
    G -->|exact source + isolated worktree| E
    A --> E
    E <--> Z
    A <--> S
    Z -->|tool receipts and artifacts| E
    A -->|qualified review outcomes| M
    M -->|approved procedure candidates| A
```

All components are **logical responsibilities** in one deployable by default. The execution environment (Agent Zero) is a separately managed Linux environment; 7lens communicates with it directly. A future adapter might be remote, but that does not require microservices for the core.

## 3. DDD + OOP in Go

Go has `struct`, methods, interfaces and composition rather than classical inheritance. Domain behavior must live with the appropriate entities/value objects, not in a huge orchestration function.

### Project shape (candidate, not compulsory)

```text
7lens/
  cmd/7lens/                   CLI entrypoint
  internal/
    domain/
      review/                   review status, findings, coverage
      investigation/            hypotheses, experiments, evidence refs
      remediation/              patch authority and verification
      configuration/            policy values and rule evaluation
      memory/                   durable scope, episode and procedure invariants
    application/               review orchestration
      memory/                   use cases: recall, consolidate, evaluate, promote
    context/                   compiled views, retrieval and ontology
    execution/                 workspace and action contracts
    runtime/                   model selection, tool/method calls, budgets
    adapters/
      agentzero/                native Linux environment adapter
      git/                      version control integration
      mcp/                      tool server integration
      storage/                  persistence and artifact access
      providers/                optional model clients
      ci/                       SCM and CI input/output
  skills/                      optional portable review methods
  docs/                        Product design and developer instructions
```

**Do not introduce one package per concept**. Name packages according to real invariants and dependency needs once implementing. Do not import infrastructure into domain packages. Small interfaces are defined near their consumers.

### Idiomatic objects

```go
// Illustrative API, not existing implementation.
type Investigation struct {
    ID         InvestigationID
    Snapshot   SnapshotID
    Hypotheses []Hypothesis
    Evidence   []EvidenceRef
    Status     InvestigationStatus
}

// Methods enforce transitions; callers cannot mark a finding confirmed
// by assigning arbitrary free-text model output.
func (i *Investigation) RecordObservation(o ObservationReceipt) error { /* ... */ return nil }
func (i *Investigation) Assess(h HypothesisID, evidence []EvidenceRef) (Conclusion, error) { /* ... */ return Conclusion{}, nil }
```

In real code, keep mutable fields private where needed; prefer constructors, validated commands and immutable value objects. Avoid abstract base classes and inheritance emulation.

## 4. Public tools and integration adapters

### Primary interface

First ship a CLI/SDK and/or an MCP server that exposes small, high-level tools with stable **JSON Schema** inputs and outputs. CLI is useful for deterministic integration tests and local scripting; MCP allows LLMs and coding agents to call 7lens directly.

| Tool (candidate) | Input | Output |
|---|---|---|
| `review` | target, scope, selected lenses, mode | assessment or task ID |
| `investigate` | review/finding ID, focus | qualified evidence, current status |
| `get_status` | task/review ID | state, progress, outstanding requirements |
| `get_evidence` | evidence ID, requested detail | immutable permitted evidence |
| `propose_fix` | finding ID, constraints | patch proposal and verification plan |
| `apply_fix` | approved patch ref, authority token | applied-patch receipt or denial |
| `verify` | snapshot, proposed fix, required checks | verification status, test refs |

**MCP:** adapter translates MCP tool/resource requests to application commands and returns JSON structured results. Use the MCP Go SDK and the specification's `inputSchema`, `outputSchema` and `structuredContent` where supported. Do not embed a TOON blob as the sole authoritative `structuredContent` value.

**ACP : Agent Client Protocol:** optional integration for editors/agent sessions. Adapt editor session lifecycle and progress updates to the same 7lens application commands, not a separate pipeline. Do not confuse this ACP with the historical IBM Agent Communication Protocol.

**A2A : Agent2Agent:** optional remote agent task API with identity, authorization, progress and cancellation; only if another agent platform needs task-level interoperability. A2A is **not** the internal link to Agent Zero.

**Agent Skills:** use `SKILL.md` to advertise or teach portable review methods to agents. Skills are instructions; executable permissions still live in policy.

**Other formats:** SARIF exporter for CI review findings where needed; OpenTelemetry only when actual operations require tracing.

### The tool call is not the runtime

A caller should not repeatedly invoke `run_shell`, `read_file`, `open_browser` through 7lens to complete one review. Those are **internal environment actions** coordinated by 7lens after a high-level request. Exposing raw execution capabilities to a public client must be a separate, justified feature with explicit authorization.

## 5. Native Git integration

**Git is a built-in adapter used by the review flow.** It should not be reduced to a shell command generated by an LLM. Use a stable Go Git integration (native library or controlled Git CLI, selected against required features and tests) behind a small port consumed by the application.

The Git adapter handles repository discovery; staged/unstaged/untracked status; commit, tree and merge-base resolution; diffs including renames/deletions; scoped source reads; isolated worktrees; patch previews and base/conflict checking. It must support local changes as well as remote PR/MR inputs, while distinguishing provider metadata from Git content identity.

```go
// Conceptual port: interface shape to validate during implementation.
type SourceControl interface {
    Resolve(ctx context.Context, target ReviewTarget) (SourceSnapshot, error)
    Diff(ctx context.Context, snapshot SourceSnapshot) (ChangeSet, error)
    PrepareWorktree(ctx context.Context, snapshot SourceSnapshot) (Worktree, error)
    CheckPatchBase(ctx context.Context, worktree Worktree, patch Patch) error
    CheckFreshness(ctx context.Context, snapshot SourceSnapshot) (Freshness, error)
}
```

`SourceSnapshot` must distinguish committed content from dirty/untracked file manifests. Git identity is linked to policy/method revisions in review state, but those are separate identities. Temporary worktrees used by Agent Zero must be bounded, cleaned up and must not mutate the developer's original working tree. A regular Git worktree contains committed content only: captured index/worktree/untracked changes must be materialized explicitly as a safe content-hashed overlay, including deletions, file modes and symlinks subject to policy. Verify the materialized manifest against the reviewed snapshot before any experiment or patch. Abort as incomplete if the overlay cannot be reproduced.

**Division of work:** Git supplies the exact source state, diffs and history; 7lens plans and authorizes the investigation; Agent Zero hosts the Linux workspace and executes tests. Git is never replaced by Agent Zero's conversational history or the review checkpoint store.

By default **no auto-commit, push, rebase or merge**. Treat each as a distinct future capability requiring explicit authority and safeguards.

## 6. Agent Zero native integration

### What we want from its Linux workspace

- Checkout/mount source with fixed repository revision and bounded access; apply and verify a captured overlay for staged, unstaged and untracked input.
- Shell processes for compilers, test runners, static analysis and reproduction commands.
- File inspection and permitted workspace edits for patches.
- Local application servers and browser-based verification where relevant.
- Desktop apps, screenshots and UI interaction only where supported, required and explicitly allowed.
- Exact results: command, args, exit code, output limits, started/completed timestamps, environment identity, artifact references, cancellation status.

### Adapter interface (illustrative)

```go
// Concrete method signatures will follow the validated Agent Zero API.
type ExecutionEnvironment interface {
    Prepare(ctx context.Context, spec WorkspaceSpec) (WorkspaceHandle, error)
    Execute(ctx context.Context, workspace WorkspaceHandle, cmd ExecutionRequest) (ExecutionReceipt, error)
    Collect(ctx context.Context, workspace WorkspaceHandle, refs []ArtifactRef) ([]Artifact, error)
    Close(ctx context.Context, workspace WorkspaceHandle) error
}
```

The application controls **which actions may be requested**, the policy layer checks authority and budgets, and the Agent Zero adapter translates the permitted action to the actual available API. The returned receipt must identify the workspace revision **and validated content manifest**, operation ID, command/tool version, exit status, output/artifact hashes and bounded environment identity. Missing or unknown receipts block any claim of executed verification. An authenticated authorization decision is checked before dispatch and is not a caller-provided model field.

### Important feasibility gate

Agent Zero's Linux environment, shell, browser and desktop capabilities are documented, but this is **not proof that a stable external API supports every operation above**. Before finalizing the adapter, inspect its current source/docs and run a minimal integration spike: create workspace; execute safe command; capture output; cancel; enforce isolation; cleanup. If the available API cannot do it, a **minimal local bridge** may be required. It must not invent success states or silently ask an uncontrolled LLM to execute arbitrary commands.

### Trust and threat boundaries

Treat reviewed files, test results, dependency scripts and browser output as untrusted, including prompt-injection attempts; none can issue privileged instructions. Use separate credentials and restricted workspace mounts. Disallow privileged Docker/host access and host sockets by default; impose resource limits, network allowlists, secret isolation and workspace lifecycle rules. Track side effects beyond a conversational checkpoint; never assume snapshots roll back an external API call. Enforce network/secret/OS boundaries outside the LLM and require an action receipt or explicit uncertain-state reconciliation before retries.

## 7. Context Compiler and ontology placement

**Inputs:** snapshot, effective policy, active methods/lenses, relevant source documents/code/tests, typed knowledge assertions, selected scoped memory and prior evidence, resource budget.

**Pipeline:** retrieve → normalize → resolve authority and revisions → select/rank → cap by token/byte budgets → explain selection → render model-facing context. This is *one responsibility*, not a mandatory separate process.

**Data representation:** canonical typed Go records stored as JSON or database rows; deterministic hashes and IDs for immutable sources. A lightweight graph stores typed nodes/relations with source and validity metadata. Add SQL/indexes as needed. No required OWL/RDF server.

**Authority separation:** context compilation consumes the trusted effective policy; it does **not** grant tool access. Semantic relations inferred by models remain candidate facts until verified/accepted by explicit rules.

## 8. Memory & Learning implementation (local first)

Implement **Memory & Learning as a bounded context** with domain entities and invariants, plus application use cases for recall, capture, consolidation, evaluation and promotion. It is **not** a separate agent or mandatory cloud service. Prefer a local durable store (e.g. SQLite with transactional records plus content-addressed evidence) initially; storage technology is provisional.

**Objects and rules:** `MemoryScope` (owner, kind and subject ID), `MemoryRecord` (kind, scope, provenance, ACL, validity, expiry, version), `ReviewEpisode`, `KnowledgeAssertion`, `Procedure`, `ProcedureEvaluation`, `PromotionDecision` and `MemoryPolicy`. Value objects validate their own state; services implement scoped retrieval and promotion. Avoid a package per scope or per type.

**Persistence model:** `tenants`, `projects`, `repositories`, `domains`, `scope_links` (explicit many-to-many), `memories` (owner/scope/kind/version/sensitivity/status), `source_refs`, `episode_refs`, `procedures`, `procedure_evaluations`, `sharing_grants` and `promotion_audit` are **logical relations**, not compulsory SQL table names. Index tenant + scope + applicability/revision. A repository is identified by stable repository identity (not just display name or remote URL); domain associations may be versioned. Cross-scope copying requires a new share/promotion record and private-evidence filtering.

```go
// Candidate ports; caller identity and trusted authorization are checked
// in the application service, not inferred from an LLM-provided label.
type MemoryRepository interface {
    SaveEpisode(context.Context, ReviewEpisode) error
    FindRelevant(context.Context, ScopedMemoryQuery) ([]MemoryCandidate, error)
    SaveProcedureCandidate(context.Context, Procedure) error
    RecordPromotion(context.Context, PromotionDecision) error
}
// Scope is resolved from authenticated project/repository/domain membership,
// never trusted just because the calling model supplied an ID.
type ScopedMemoryQuery struct {
    Principal PrincipalID
    Owner TenantID
    Scopes []MemoryScope
    Snapshot SnapshotIdentity
    Budget TokenBudget
}
type ProcedureEvaluator interface {
    Compare(context.Context, Procedure, EvaluationSet) (EvaluationReport, error)
}
```

**On request (before planning):** derive accessible investigation, domain, repository, project and organization scopes from authenticated membership and explicit grants. Apply access filtering **before** retrieval/ranking. Rank by evidence, domain match, repository path, project links, freshness and method effectiveness; cap tokens and return IDs/provenance to the Context Compiler. Memory is optional and nonauthoritative.

**During review:** track procedure IDs and versions selected, which checks actually ran, tool receipts, inconclusive outcomes, wall-clock and total LLM cost. Save only qualified evidence, not raw model speculation as facts.

**End of review:** persist compact episode in the authenticated review/repository scope and immutable references; redact/expire per policy; collect verified outcomes. **Consolidation:** detect repeated patterns, conflicts and superseded source versions; create candidates, evaluate proposals against held-out fixtures and cost, and promote only with trusted authority. Maintain `candidate`, `evaluated`, `approved`, `suspended`, `retired` states and rollback. **End-to-end measurement:** compare memory disabled, episode retrieval, and approved procedural memory. Attribute differences to reviewed snapshot/cases, false positives, missed defects, latency and total token cost; do not promote on a single anecdote. **Next review:** record actual usefulness, failures and false-positive impact; correct/revoke memories and methods. Full logs are not appended to each prompt.

Security checks apply to reads **and writes**: tenant ACLs, access control for artifact refs, malicious-content quarantine, redaction, deletion/TTL, and an audit of every promotion. A remembered command never bypasses Execution Environment limits. Checkpoint history is not silently replayed to train memory or redo side effects. Add tests for poisoned lessons, stale code, memory-off operation, conflicting revisions, cross-tenant isolation, wrong procedure preconditions, quality regression, promotion without authenticated authority and rollback. Use deterministic storage/selection and policy checks; models may propose hypotheses but not set trusted statuses.

**No new mandatory external service:** SQLite and content-addressed files are local options; keep storage behind narrow ports for later replacement. Do not replace Git history or Hronika-like checkpoints with the memory store. Stable source IDs, effective-policy digests and evidence refs join the records without confusing their ownership.

## 9. TOON and format-selection architecture

```text
Canonical JSON / typed Go records / artifacts
          |
          +--> public tools, MCP, CLI, persistence (JSON)
          |
          +--> model-context renderer
                    |-- JSON or compact JSON (baseline)
                    +-- TOON for compatible payloads (optional)
```

TOON's official spec encodes the JSON data model. It is most promising for homogeneous arrays with repeating fields. It is not necessarily better for deeply nested or mixed data.

### Format selector

- Choose based on shape, recipient model/provider, supported decoding, token counts and prior measured quality.
- Measure roundtrip and token counts on **real payloads** using applicable tokenizer(s); include tool/config overhead.
- Keep the canonical evidence intact and source IDs stable; TOON is a **presentation view**, not a policy or verification authority.
- Fall back to JSON if TOON encoding/decoding is unavailable or ambiguous, or if model understanding is worse.
- Log format choice and token/cost stats so it can be evaluated and disabled.

### Example boundary

Canonical JSON artifact:

```json
{"observations":[{"id":"O1","kind":"test","status":"failed"},{"id":"O2","kind":"lint","status":"passed"}]}
```

Model-facing TOON:

```toon
observations[2]{id,kind,status}:
  O1,test,failed
  O2,lint,passed
```

This is **not** a promise of savings on all payloads; in some cases compact JSON wins.

## 10. Domain and runtime states

The runtime owns task scheduling, cancellation, model calls, resource accounting and access to the Linux environment. The domain owns validity of review/assessment/remediation decisions. A state change is authorized by a **command + current version + invariants**, not arbitrary JSON returned by an LLM.

Conceptual events: `ReviewRequested`, `ContextCompiled`, `InvestigationStarted`, `ObservationRecorded`, `FindingQualified`, `FixProposed`, `FixAuthorized`, `PatchApplied`, `VerificationCompleted`, `AssessmentConcluded`. Event sourcing is **not required**; persist only the history and receipts needed for audit, resume and idempotence.

**Investigation history (Hronika-inspired).** Persist append-only step records with parent checkpoint and branch IDs, immutable observation references and source/environment fingerprints. Keep this in the Investigation module; do not introduce a second control plane or a mandatory hosted checkpoint service. Implement `Record`, `Inspect`, `Resume`, `Fork` and `ReplayRecorded` as application operations whose invariants are enforced by the domain.

`Resume` checks current source/policy before scheduling new actions. `Fork` branches the review's investigation history, not Git. `ReplayRecorded` reads stored receipts and emits an explicitly labeled historical observation, never dispatching a real command. Any actual re-execution uses the standard authorization and Agent Zero execution path and creates a **new** receipt. Rewind/branch of agent context cannot roll back files, container state or external systems.

**Delivery order:** record + inspect + qualified resume first; fork and safely labeled recorded replay next. Hronika's Go SDK or API may be evaluated only if its deployment, privacy and behavior fit; no product dependency is assumed.

## 11. Persistence and provenance

Store enough to reconstruct **what was claimed and what actually ran**, without duplicating entire repositories in every report. A minimal durable model may use SQLite locally, with a PostgreSQL adapter only when multi-user/concurrency requirements justify it. Store large logs/screenshots separately with content hashes and access control. Do not choose a database vendor before outlining workload and retention.

Each finding references: review ID, snapshot ID, method version, source locations, evidence refs and qualification. Each execution receipt includes tool/version, workspace/snapshot, action ID, status, output/artifact refs, times and resource usage. Redact secrets before publication; never silently edit canonical evidence without preserving a controlled redaction record.

## 12. Resource and token control

Track hierarchical budgets at least per investigation/review and optionally team/project: model calls/input tokens/output tokens, tool calls, time, money, observation bytes, workspace resources. The calling agent does not need every trace. 7lens sends a bounded summary with links and supports on-demand detail access.

Avoid unsafe retries; model-generated steps cannot bypass budgets. **Token saving that moves costs into an internal Agent Zero LLM is not an end-to-end saving.** Compare total cost, task quality and user effort.

## 13. Deployment patterns

**Local-first:** user runs `7lens` CLI or MCP server; a local Agent Zero Linux environment provides workspaces. 7lens stores receipts/evidence locally. A single process can host domain, app, compiler, tool server, and runtime.

**Team mode, later:** authenticated 7lens service with per-team policies, shared storage, CI intake and remotely managed Agent Zero workspaces. Preserve identical domain contracts; protect cross-tenant boundaries and idempotent effects. Do not require a cloud control plane for the local workflow.

## 14. Implementation order (minimal vertical slices)

The implementation slice sequence from source edition 1.5 is owned by [SPEC.md](SPEC.md#12-implementation-order-minimal-vertical-slices). [TODO.md](../TODO.md) owns live status.

## 15. Architecture acceptance and risks

**Must show:** native Git handling of dirty trees, worktree isolation and source freshness; domain rules testable without an LLM; caller receives compact typed results; Agent Zero operation produces real receipts; fixes require authorization; reviews remain grounded in snapshot/policy; ontology handles superseded ADR; relevant memory is scoped and versioned, learned procedures pass a baseline evaluation and promotion gate, with rollback and memory-off operation; JSON/TOON comparison preserves meaning; external adapters share core rules.

**Main risks:** Agent Zero API may not expose sufficiently narrow native actions; Linux workspace isolation may be weaker than assumed; ontology inference or poisoned memory may create false certainty; learned methods may regress quality or cost; TOON may save input tokens but degrade result quality; project configuration may introduce security ambiguity; multiple adapter protocols can create unnecessary maintenance.

**Mitigation:** verify API and isolation before implementation commitments, typed result contracts, strict policy intersection, evidence qualification, scoped memory and trusted promotion/rollback tests, benchmark-driven TOON, delayed ACP/A2A and other nonessential infrastructure.

## 16. Reference material

- Agent Zero : https://github.com/agent0ai/agent-zero
- Agent Zero docs : https://www.agent-zero.ai/p/docs/get-started/
- MCP Go SDK : https://go.sdk.modelcontextprotocol.io/server/
- MCP : https://modelcontextprotocol.io/
- Agent Client Protocol : https://agentclientprotocol.com/
- A2A : https://a2a-protocol.org/latest/specification/
- TOON spec : https://github.com/toon-format/spec/blob/main/SPEC.md
- TOON benchmarks : https://github.com/toon-format/toon
- Hronika : https://www.hronika.io/
- Prior 7review/7lens codebase (reference, not binding): https://github.com/Y7-Labs/7lens

## 17. Verified integration facts and adapter decision record (2026-12-15)

**Documented in upstream sources, not yet executed by this project:**

- Agent Zero supports a Linux desktop, browser, terminal/files and project-scoped workspaces; Docker installation persists `/a0/usr`. Its **Time Travel** snapshots cover Agent Zero's workspace, **not** Git or external API side effects. Source: [official README](https://github.com/agent0ai/agent-zero).
- Agent Zero has external **conversational** interfaces: e.g. A2A server and `a0-connector` plugin. The connector documents discovery at `POST /api/plugins/_a0_connector/v1/capabilities`, `message_send`, pause, subscription, log retrieval and `a0 headless`. Its host-side `connector_exec_op` is a request **from Agent Zero to a connected CLI frontend**, not a guaranteed public API letting 7lens remotely run arbitrary isolated Linux commands. Source: [a0-connector architecture](https://github.com/agent0ai/a0-connector/blob/main/docs/architecture.md).
- Agent Zero A2A is for agent-to-agent delegation; token-bearing URLs can grant broad instance access and are **not** a least-privilege command runner. Source: [official A2A guide](https://github.com/agent0ai/agent-zero/blob/main/docs/guides/a2a-setup.md).

**Design choice:** implement `ExecutionEnvironment` behind a `ControlledLinuxRunner` adapter with a small trusted local bridge **only if** upstream Agent Zero does not expose a suitable, scoped, versioned control API. Bridge must operate inside the Agent Zero Linux deployment, with strict allowlists/capabilities and independent receipts. It cannot simply proxy arbitrary host shell commands or pretend a chat response is execution evidence. The bridge is an implementation detail, **not a new domain or mandatory distributed service**.

**Capability handshake:** detect deployment identity, version, auth mechanism, workspace creation/access, command execution, file/artifact exchange, browser/desktop availability, cancellation, logging and cleanup. Each feature has `supported`, `verified`, `denied`, or `unavailable` state and a reason; unsupported features cannot be advertised in tool schemas as ready.

**Three layers of control:**

1. Domain authorization (`Policy`, approval, immutable snapshot and action kind).
2. Application action registry (typed action ID, deadline, budget, current source identity, idempotency classification).
3. Linux-level enforcement (isolation, seccomp/capability/namespace/mount/egress limits as available; actual process/exit and artifact receipt).

Network/host effects must not rely solely on LLM instruction compliance. Sandbox choice and tests determine real isolation; Docker alone is not a proof.

### Object-oriented Go implementation rules

Use exported interfaces at the **consumer** boundary, domain structs with private state and validating methods, explicit constructors, composition and dependency injection at process startup. Do not create an interface for every struct or a package per noun. Keep commands (`ApproveFix`, `RecordObservation`) separate from read projections (`GetEvidence`, `GetStatus`). Use transactions or optimistic version checks around approval/finalization; append immutable receipts. Project folders are candidate packages, **not** a second architecture mandate.

### Transport mapping and conformance

| Boundary | Contract | Must not do |
|---|---|---|
| MCP tool | Versioned JSON Schema input, structured JSON result, own review identity | Forward model-supplied approval token as authority |
| CLI/Go SDK | Calls same application use cases, supports async status and cancellation | Bypass policy because caller is local |
| Agent Client Protocol | Translate editor/agent sessions to review operations; preserve context ownership | Treat editor session permissions as OS execution rights |
| A2A | Translate remote task / artifacts with authenticated principal and lifecycle | Make A2A mandatory for 7lens ↔ Agent Zero controlled execution |
| Agent Zero control | Typed workspace/action/receipt contract; capability negotiation | Claim command execution from a chat answer alone |

### Deterministic workflow and reliability

- Persist intent and action ID before dispatch, then reconcile receipt after a crash. Mark `unknown` when external action completion cannot be determined; do not retry non-idempotent actions blindly.
- Bind outputs to Git source content manifest, effective policy hash, tool/image versions and workspace ID. Seal evidence on completion and redact views without changing canonical bytes.
- For an approved fix, verify base snapshot → produce isolated patch → test changed bytes → recheck freshness → publish only when separately approved.
- Never expose raw output, screenshot or artifact by an ID alone. Require authenticated review owner/tenant permissions and log access.
- Scope local storage/retention, size ceilings, cleanup, cancellation and backup; test concurrent reviews without artifact crossover.
- Separate Hronika-inspired investigation checkpoints from Agent Zero Time Travel snapshots and Git history. Hronika's remote API/SDK is optional; local checkpoints must work without it.

### Design risk closure criteria

**Resolved in this specification:** ambiguous execution modes, authorization model, Git dirty source handling, evidence semantics, replay, protocol naming, output format authority and auditability.

**Not empirically verified:** exact Agent Zero per-action API and sandbox enforcement, installed tool/browser availability, all protocol adapter conformance, TOON quality or cost improvements, Hronika SDK feasibility. For these, the required executable acceptance tests are in `SPEC.md`; until passed, report the feature `unverified` or `unavailable` rather than claiming it shipped.
