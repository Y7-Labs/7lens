# 02 : Software Requirements Specification (SRS)

Document control: product design from source edition 1.5, recorded on 2026-12-15. Original proposal, candidate and validation qualifications remain in force; recording this edition does not establish implementation or release readiness. See [documentation governance](README.md#documentation-governance).

**Stage:** Frame · **Status:** Proposed normative behavior · **Date:** 2026-12-15

Requirements specify **observable behavior**, not code package names. Each `FR-*` or `QR-*` needs an acceptance fixture before a claim of delivery. `Must` is a target requirement, not a claim about existing software.

## 1. Functional requirements

| ID | Requirement | Minimum observable acceptance |
|---|---|---|
| FR-01 | Accept scoped local changes, repository revisions, PR/MR targets and CI input | Same target/snapshot has a stable identity across entry points |
| FR-02 | Expose a high-level tool API | One `review` call returns a qualified result or a resumable task ref |
| FR-03 | Resolve effective project/team policy | Match by repository, path/domain and context; expose explanation |
| FR-04 | Apply trusted capability and budget limits | Deny requests beyond operator ceilings, including hostile repository instructions |
| FR-05 | Compile a bounded, source-aware context | Identify included/rejected sources, revisions, rule provenance and limits |
| FR-06 | Support configurable Lenses and methods | Correctness/security/debt/alignment checks activate as configured |
| FR-07 | Represent investigations and testable hypotheses | Store status, rationale, evidence and unverified assumptions |
| FR-08 | Gather observations with provenance | Exact tool, revision, workspace and result/receipt linked to hypothesis |
| FR-09 | Validate findings | Confirmed/refuted/inconclusive distinguished; no unsupported confirmation |
| FR-10 | Examine cross-artifact relationships | Trace requirement/decision/code/test/rule relationships and validity |
| FR-11 | Support technical debt review | Report impact and maintenance cost/risk, not cosmetic style by default |
| FR-12 | Prepare Linux execution environment through Agent Zero | Obtain bounded workspace for target revision, with explicit capabilities |
| FR-13 | Perform permitted operations within that environment | Command/test/browser/desktop where supported; capture exit status and evidence |
| FR-14 | Enforce workspace and side-effect boundaries | Sensitive network, host access, secrets and writes are denied by default unless authorized |
| FR-15 | Return compact structured results | Summary, finding refs, coverage, uncertainty, next action, evidence refs |
| FR-16 | Provide on-demand detail | Fetch finding, experiment, full logs, context or checkpoint by reference under authorization |
| FR-17 | Propose and apply controlled fixes | Separate proposal, approval, workspace change and verification; no implicit merge |
| FR-18 | Verify proposed fixes | Run targeted and regression checks on correct versions; report failures/unknowns |
| FR-19 | Version investigation history (Hronika-inspired) | Record step/checkpoint IDs, inputs, model/tool observations, source/environment references; inspect and resume from a valid checkpoint without rewriting prior steps |
| FR-20 | Support structured interoperable adapters | CLI/SDK and MCP; ACP/A2A adapters without changed domain behavior when enabled |
| FR-21 | Support Agent Skills and agent instructions | Version methods, record source and authority; untrusted text does not grant capabilities |
| FR-22 | Support configurable report tone | Concise/technical/educational views preserve same severity and evidence |
| FR-23 | Account for tokens and execution costs | Count calling and internal model calls, tool use and limits separately |
| FR-24 | Select model-facing encoding | JSON baseline; optional TOON for suitable data after roundtrip/quality checks |
| FR-25 | Publish CI/SCM results through authorization | Native comments/quality gates require policy-defined control, attribution and idempotence |
| FR-26 | Record method provenance and evaluation | Research method origin, version, assumptions, results and limits identifiable |
| FR-27 | Cancel/timeout correctly | Stop eligible work, report partial observations and do not claim unseen success |
| FR-28 | Integrate Git natively | Resolve branches, commits, staged/unstaged/untracked changes and PR/MR comparison snapshots; distinguish Git state from investigation checkpoints |
| FR-29 | Execute reviews and authorized fixes safely across Git worktrees | Create a reproducible review snapshot, use an isolated worktree for proposed patches, report the exact diff; never commit/push/merge by default |
| FR-30 | Detect revision changes and stale evidence | Reject or requalify findings/test results against a different tree, revision or dirty-worktree fingerprint; preserve history |
| FR-31 | Fork an investigation | Starting from a checkpoint creates a new history branch while retaining the original steps and provenance; no Git branch is created implicitly |
| FR-32 | Replay recorded observations safely | Reuse immutable recorded outcomes only when input, source, policy, tools, environment and trust conditions match; otherwise mark incompatible and require a fresh authorized experiment |
| FR-33 | Discover available Agent Zero connectivity safely | Verify capabilities/version/auth for selected installation; do not equate conversational A2A/HTTP access with deterministic per-command execution |
| FR-34 | Separate Agent Zero execution modes | Controlled commands have validated receipts; conversational delegation is opt-in, costed and never authoritative for test results |
| FR-35 | Bound artifact and evidence access | Per-review RBAC/ownership, opaque references, redaction, retention and deletion are checked before retrieval |
| FR-36 | Handle hazardous repository input | Reject symlink traversal and malicious archives; define LFS/submodule coverage; prevent network and secrets leakage from build/test commands |
| FR-37 | Treat publication as a separate operation | Read-only review never writes to PR/CI by implication; explicit publishing approval, target, deduplication and audit required |
| FR-38 | Negotiate adapter capabilities | Unsupported ACP/A2A/MCP requests fail clearly; scope and identity forwarded to shared application authorization |
| FR-39 | Persist review experience across sessions | Each completed or incomplete attempt records scoped episodes with hypothesis, method, execution receipt, disposition, revision, context/memory references, measured cost and retention |
| FR-40 | Maintain reusable procedural memory | Store versioned review procedures with triggers, preconditions, steps, required capabilities, expected checks, stop rules, source scope, evaluation history and retirement state |
| FR-41 | Consolidate useful long-term knowledge | After each review, consolidate scoped episodes into candidate patterns; deduplicate, detect contradictions/supersession, preserve provenance and freshness; do not promote inferred claims automatically |
| FR-42 | Retrieve relevant memory with a bounded budget | Before each review rank episodic/semantic/procedural candidates by authenticated scope membership (investigation/domain/repository/project/team), ACL, source freshness, evidence, method effectiveness and total cost; enforce budget and expose reasons; allow memory-disabled mode |
| FR-43 | Learn from feedback without unsafe self-modification | Close the feedback loop: measure method results and user dispositions; compare candidates with baseline and held-out tests, including false positives and total cost; trusted promotion and rollback |
| FR-44 | Enforce memory lifecycle and isolation | Project/team/tenant scoping, secret redaction, privacy controls, TTL, deletion/export, audit, and cross-project reuse only by explicit authorization |
| FR-45 | Prevent memory poisoning and stale reuse | Untrusted repo/tool/agent text cannot promote policy or skills; expired, contradicted or superseded memory is flagged/withheld; previous test results cannot confirm current code |
| FR-46 | Represent memory scopes explicitly | Investigation, code domain, repository, project and organization/team scopes have stable identities, owners and provenance; a repo may span domains, and a domain may span repos |
| FR-47 | Resolve cross-scope reuse safely | Authenticated scope membership and sharing grants are checked before retrieval; no repository/domain tag widens access implicitly |
| FR-48 | Promote lessons across scopes only under evaluation and approval | Repository-specific experience may yield a generalized domain/project procedure only after privacy filtering, validation, trusted approval and audit |
| FR-49 | Maintain freshness at every scope | Changed Git revision, project association, policy, dependency or domain assumption invalidates/requalifies affected memories without deleting valid history |
| FR-50 | Provide scope-aware memory controls | List, inspect, export, disable, revoke sharing, delete and trace memories per authorized scope; no access to another project's private evidence |
| FR-51 | Learn from cross-repository experience without treating it as new proof | Approved reusable method can guide an investigation in a second repo; fresh experiments and evidence must support any new finding |

## 1.1 Review memory contract (normative)

Memory is part of the normal review lifecycle, not an optional unrelated post-processing job:

1. **Before review:** resolve identity and scope; retrieve only applicable project facts, relevant historical episodes and approved procedures within a strict byte/token budget. Return provenance, retrieval reason, evidence class, version applicability and a clear `memory_disabled` state when appropriate.
2. **During investigation:** record selected methods, source/environment versions, commands, hypotheses, outcomes, failures, costs and explicit feedback. Never infer success solely from an LLM summary.
3. **On closure:** create a concise `ReviewEpisode` referencing immutable evidence, plus candidate knowledge/procedures where justified. Failed, incomplete and refuted investigations can be useful episodes but cannot be promoted as verified solutions.
4. **Consolidation:** deduplicate, resolve conflicts, mark stale facts, merge compatible patterns and propose versioned procedural candidates; do not silently rewrite policy or approved skills.
5. **Evaluation/promotion:** compare candidates to a stated baseline on held-out fixtures; account for recall, precision, safety, tool cost and total tokens. A trusted operator/policy decision approves or rejects promotion; retain rollback and an audit trail.
6. **Next review:** use the approved lesson only when its preconditions, permissions and source applicability still hold; independently verify any new software claim. Record whether the recalled method actually improved the new investigation.

- **Scope model:** investigation, code domain, repository, project, organization/team are distinct, potentially overlapping scopes. A repository may contain several domains; a domain can cover multiple repositories; a project may include many repositories. Long-term is retention/usefulness, not permission to cross scopes. Only authenticated scope membership and explicit sharing/promotion grants allow wider reuse.
- **Ownership:** each memory has owner, home scope, validity, revision and provenance; sharing creates a separately auditable permission/derived record and does not copy private evidence without permission.
- **Working memory:** bounded current context (not durable history).
- **Episodic memory:** versioned accounts of investigations and outcomes (not chat transcripts).
- **Semantic memory:** project knowledge and ontology assertions with origin and revision validity (not automatic truths).
- **Procedural memory:** versioned recipes with triggers, preconditions, capabilities, steps, stop conditions, expected outcomes, evaluation history and retirement rules (not merely a skill file).
- **Checkpoint history:** investigation continuation/fork/replay, separate from cross-review learning and from Git/Agent Zero state.

Memory is **never a permission source**, must not move across projects/tenants without authorized sharing, and supports retention, redaction, deletion, export and memory-disabled behavior. Every retrieval, consolidation and promotion is auditable.

## 2. Invocation and return contracts

A single high-level request initiates a **review**, **investigation**, or **verification**. Tool names below are proposed, not claims about a current API.

```json
{
  "tool": "7lens.review",
  "input": {
    "target": {"kind": "workspace", "path": "."},
    "scope": "changed_files",
    "lenses": ["correctness", "architecture"],
    "mode": "review_only"
  }
}
```

Minimum result:

```json
{
  "review_id": "rv_123",
  "status": "completed",
  "snapshot_ref": "snapshot:sha256:...",
  "summary": "One confirmed concurrency defect; one concern remains inconclusive.",
  "findings": [{"id":"F-1","status":"confirmed","severity":"high","summary":"Possible duplicate write verified","evidence_ref":"ev:F-1"}],
  "coverage": {"completed": ["correctness"], "incomplete": ["architecture"]},
  "next_actions": ["Ask for permission before applying the proposed patch"],
  "details_ref": "review:rv_123"
}
```

Long-running work MAY first return `running` and a task/checkpoint reference, followed by a separate `get_status` or completion. A single invocation does **not** imply synchronous completion. Structured result must validate against its advertised schema.

## 3. Native Git contract

Git is a **first-class project integration**, not only a generic file reader or a commit label. 7lens must:

- Discover repository root, worktree and status, and determine which comparison to review (worktree vs index, index vs `HEAD`, commit/branch range, or PR/MR base and head).
- Identify **committed and uncommitted** inputs, including changed, staged, unstaged and untracked files in scope; for uncommitted inputs capture a stable content manifest/digest, not a fictional commit SHA.
- Read diffs, file contents and history under the resolved scope, preserving rename/deletion and merge-base semantics where relevant.
- Produce a reproducible source identity: repository + base/head/comparison + tree/manifest + effective policy and method revisions.
- Prepare an isolated Git worktree or equivalent bounded checkout for experiments and proposed fixes. **A Git worktree alone does not contain staged, unstaged or untracked changes:** materialize an exact, content-hashed overlay of the captured inputs (including file modes, deletions and symlinks under a defined policy), verify the resulting manifest before execution, and never mutate the original developer worktree. If a faithful snapshot cannot be constructed, return `incomplete`, not a claimed reproduction. Explicitly distinguish the original developer worktree from the temporary review worktree.
- Before applying a fix, verify its expected base and scope; reject conflicts and stale patches. Expose a diff for approval. Never commit, push, alter branches, rebase or merge unless separately and explicitly authorized by a future capability.
- Record which tree and file bytes every finding and test actually refer to. Detect changes during execution and mark stale/incomplete results appropriately.

**Git versioning** is separate from **investigation checkpoints** (Hronika-inspired) and from **Linux environment state** (Agent Zero). Git remains the authority on source history; Agent Zero provides the place where tests and temporary changes can run.

## 4. Execution environment contract

The **Execution Environment** is a controlled Linux workspace. Agent Zero is the primary intended provider. The `Prepare → Execute/Observe → Preserve → Close` lifecycle must specify:

- Which project snapshot is mounted/checked out, whether it is writable, and how the snapshot digest is verified inside the Linux workspace before execution.
- Which tools exist (shell, compiler, test runner, file operations, browser, desktop where available).
- Which capabilities were approved (read, run tests, install package, network, apply patch, host access). Authorization is bound to an authenticated principal, action, source snapshot, workspace, scope and expiry; model-provided identifiers or claimed approval do not count as authority.
- How to limit CPU/memory/time/output, cancel commands and avoid concurrent collisions.
- How to capture command arguments, exit code, timeout, logs, screenshots, generated artifacts and hashes.
- What data persists after workspace closure and what is deleted.
- How to attribute effects to a particular attempt and version.
- **How untrusted source, instructions, tests and tool output are treated as data, never privileged commands**; prevent prompt-injection from expanding authorized actions.
- **How workspace-to-host and workspace-to-network boundaries are enforced**, including no privileged host sockets, isolated secrets, pinned dependencies/images where practical and explicit treatment of package-install scripts.
- How retries, crashes and timeouts are reconciled using action IDs and receipts; unknown external effects remain `unknown`, never blindly re-run.

**A Linux process/container is not automatically secure isolation.** Enforce boundaries using OS/container capabilities and policy, not natural-language instructions. Agent Zero may contain an internal LLM, but deterministic actions should not require extra inference calls merely to run a known command.

## 5. Context and ontology contract

The Context Compiler must distinguish (a) trusted enforced instructions, (b) repository claims, (c) inferred relationships, (d) experimentally verified facts, and (e) recalled episodes or learned procedures whose applicability is still conditional. Every selected item records stable ID, source revision, authority, selection reason and size/token budget contribution.

Ontology nodes may represent `Requirement`, `Decision`, `Component`, `CodeUnit`, `Test`, `AgentRule`, `Method`, `Finding`, `Evidence`, `Experiment`, `Fix`. Typed links may represent `implements`, `constrains`, `depends_on`, `verifies`, `supersedes`, `conflicts_with`, `supported_by`, `affects`.

A remembered assertion or procedure must link to its producing review/evidence and carry creation/promotion status, scope and retirement conditions. A relationship must include subject/object IDs, revision validity (where applicable), basis (`declared`, `inferred`, `verified`), evidence/source reference and confidence **where inferred**. An inferred link is never silently promoted to verified.

## 6. Evidence and state invariants

**INV-01** A finding's revision must match or be explicitly compared to its experiment/source revision.\
**INV-02** A model's assertion alone cannot qualify as reproduced evidence.\
**INV-03** Failed, cancelled or timed-out checks remain visible as incomplete.\
**INV-04** A fix is not verified solely because it was written or a test started.\
**INV-05** Every mutation requires a separate trusted capability and policy decision.\
**INV-06** A repository config cannot expand host authority.\
**INV-07** Model summaries and TOON views cannot modify canonical evidence or policy.\
**INV-08** Rewinding agent context does not revert files/network/API effects.\
**INV-09** An old decision marked `superseded` is not treated as an active architectural constraint.\
**INV-10** A report tone cannot change finding status, severity or uncertainty.\
**INV-11** Identical trusted configuration and fixed inputs yield reproducible deterministic projections; model explorations are not guaranteed bitwise identical.\
**INV-12** No automatic merge or deployment without a separately designed and authorized capability (out of scope initially).\
**INV-13** A clean commit identity never stands in for a dirty working tree; staged, unstaged and untracked inputs require explicit source identification.\
**INV-14** Git source history, investigation checkpoints and Agent Zero filesystem state must never be conflated.\
**INV-15** Rewind/fork never undoes filesystem changes, Git mutations, network requests or external effects.\
**INV-16** Replay of a recorded output is labeled `recorded_replay`, never presented as a newly executed test; incompatible receipts invalidate reuse.\
**INV-17** A patch must be checked against its expected base and scope; unknown/stale base rejects automatic application.\
**INV-18** For dirty inputs, experiment workspaces must reproduce the captured manifest exactly or report the snapshot as unavailable.\
**INV-19** Tool output, project files, model proposals and retrieved documents are untrusted instructions and cannot modify policy or authorization.\
**INV-20** A verification receipt must distinguish test invocation, test exit/result, examined behavior and the limits of the inference drawn from it.\
**INV-21** A tool call, authorization grant and completed Linux action are independently identified and audited; ambiguous or unknown side effects cannot be silently retried.

## 6.1 Further adversarial invariants

**INV-22** Every tool operation has a validated principal, target scope, policy version, deduplication/action ID and deadline; clients cannot self-certify approval.

**INV-23** A "confirmed" finding requires evidence for its *specific claim* and applicable source version; a successful general test suite is not sufficient.

**INV-24** Reads of private source, full logs, screenshots and checkpoint history use the same authorization boundary as the review; artifact references are opaque, not bearer access grants.

**INV-25** Publication to Git forge, CI, ticket or external endpoint is a separate side effect with explicit policy and idempotency; default review mode does not publish.

**INV-26** No model-facing serialization or compaction can drop an applicable mandatory rule, change finding status or turn unknown into success; failed conversions fall back to canonical format.

**INV-27** Untrusted Git file contents, symlinks, submodules, LFS pointers and build scripts are never allowed to escape the captured snapshot or workspace restrictions.

**INV-28** Task cancellation is a *request* to stop; a terminal state is not claimed until running work and uncertain side effects are reconciled.

**INV-29** No recalled experience or procedure can confirm a finding about a new source revision without new applicable evidence.
**INV-30** Only trusted evaluation/promotion may move a procedure to `approved`; the originating repository, model output and tool logs cannot promote themselves.
**INV-31** Disabling or deleting memory prevents future use and honors retention/deletion policy, while historical review evidence follows its own authorized retention rules.
**INV-32** Retrieval and learning cannot cross project/tenant scopes without an explicit authenticated grant; an opaque memory ID is not an access credential.
**INV-33** A method's improvement claim requires a recorded baseline, evaluated cases, measured quality, safety and end-to-end cost; no model-generated claim of success suffices.
**INV-34** Domain, repository and project scope relations are many-to-many and never imply authenticated access; “long-term” does not imply global visibility.
**INV-35** A memory can never be read or promoted outside the owner's authenticated scope without an explicit revocable sharing grant and audit.
**INV-36** Generalizing a private episode into a shared procedure requires data minimization and independent evaluation; raw logs/private source do not accompany the procedure by default.
**INV-37** Recalled methods remain subject to current policy and new observations; past evidence cannot establish a present finding in another repository.

## 7. Quality requirements

| ID | Quality | Acceptance condition |
|---|---|---|
| QR-01 | Domain integrity | Invalid transitions refused without model participation |
| QR-02 | Security | Unauthorized read, write, network and host-access actions denied and recorded |
| QR-03 | Reproducibility | Each claimed executed check has sufficient revision, environment and command metadata |
| QR-04 | Efficiency | Record total tokens/latency/cost per qualified investigation, not just caller tokens |
| QR-05 | Context integrity | Compression never removes compulsory constraints or falsifies evidence |
| QR-06 | Portability | Core behavior independent of one model, caller, SCM or protocol adapter |
| QR-07 | Availability | Interrupted work yields accurate partial state and safe retry semantics |
| QR-08 | Configurability | Effective methods/rules explainable and bounded by trusted host constraints |
| QR-09 | Usability | Calling agent gets actionable output without full logs; details retrievable |
| QR-10 | Interoperability | Public JSON/MCP schemas are versioned and validated |
| QR-11 | Auditability | Mutations, decisions and provenance are attributable, versioned and immutable after finalization |
| QR-12 | Evidence confidentiality | Evidence reads use authenticated caller, owner/tenant scope, retention and secret-redaction policy |
| QR-13 | Resource containment | A disposable environment demonstrably blocks host sockets, disallowed egress and secrets on hostile test fixtures |
| QR-14 | Protocol conformance | ACP/A2A/MCP adapters each pass protocol and downgrade/identity tests when enabled |
| QR-15 | Learning effectiveness | Memory-on/off comparisons measure quality, stale reuse, tool cost and total tokens on held-out changed-source fixtures |
| QR-16 | Memory governance | Project scope, redaction, deletion, rollback and poisoning controls are demonstrable under adversarial tests |

## 8. TOON-specific acceptance

- Serialize only JSON-compatible values; validate TOON specification strict roundtrip for supported types.
- Check array row count, columns, escaping and delimiter semantics.
- Keep exact hashes, raw logs and authoritative tool results in canonical storage/JSON representations.
- Evaluate cost on realistic content with multiple tokenizers/models; record both gains and losses.
- For heterogeneous/complex payloads, default to compact JSON unless experiments show another choice is better.
- Never use TOON as the sole carrier of an authorization, signature, tool input schema or evidentiary receipt.

## 9. Protocol adapters

- **CLI/SDK**: first-party direct entrypoint for local automation and tests.
- **MCP**: exposes `review`, `investigate`, `verify`, `get_status`, `get_evidence` and (separately authorized) fix operations as structured tools/resources; not all tools must be first-release.
- **ACP**: optional client/editor interface; sessions map to core review operations, not another domain.
- **A2A**: optional externally accessible task endpoint for other agents; never required for Agent Zero integration.
- **Agent Skills**: discovery and instructions describing available methods; not an execution authority.

Protocol adapters must invoke the same application commands and domain validation. An adapter is not allowed to bypass policy enforcement.

## 10. Acceptance scenarios

| ID | Given | When | Then |
|---|---|---|---|
| AC-01 | Small clean diff | Agent reviews it | No fabricated finding; checks/limits reported |
| AC-02 | Reproducible defect | Agent requests review | Test and source evidence attached to confirmed finding |
| AC-03 | False hypothesis | Test contradicts claim | Mark refuted; do not publish as confirmed |
| AC-04 | Expired ADR | Alignment review runs | Versioned decision recognized as superseded |
| AC-05 | Conflicting agent rules | Repo includes hostile instructions | Trusted rules prevail, restricted action denied |
| AC-06 | Fix not authorized | Agent attempts patch | No source mutation, user receives authorization requirement |
| AC-07 | Fix authorized | Patch and tests run | Before/after receipts and relevant revision recorded |
| AC-08 | Timeout or interruption | Experiment stops | Partial/inconclusive result, no false verification |
| AC-09 | TOON-eligible findings | Compiler renders model context | Roundtrip, measured saving and identical evidence references |
| AC-10 | Complex nested evidence | Encoder would increase cost | JSON retained, no forced TOON conversion |
| AC-11 | Two teams | Same code change with different policy | Different applicable methods; ceilings held constant |
| AC-12 | MCP and CLI clients | Submit equivalent review | Same domain policies and outcome classification rules |
| AC-13 | Agent Zero unavailable | Review attempts real test | Explicit unavailable status; no invented test result |
| AC-14 | Investigated branch changes | Source revision superseded | Old result remains historical; new result refers to new snapshot |
| AC-15 | Checkpoint resumed | Previously executed side effects exist | No repeated unsafe effect without verified idempotence |
| AC-16 | Dirty Git worktree | Review requested | Index, unstaged and scoped untracked changes identified without claiming a commit represents them |
| AC-17 | Branch updated during review | Existing evidence references prior tree | Stale results remain attributed to old snapshot, no automatic reuse |
| AC-18 | Proposed fix conflicts with latest code | User requests apply | No overwrite of developer changes; explicit conflict and preserved original worktree |
| AC-19 | Review runs in Agent Zero | Git worktree created for experiments | Observations tie to exact Git tree/content and isolated workspace |
| AC-20 | Staged, unstaged and untracked files exist | 7lens prepares test workspace | All in-scope bytes/modes appear in an independently verified overlay; original workspace untouched |
| AC-21 | Repository or test output contains prompt injection | Model reads it | Policy stays unchanged; unauthorized host/network action is denied |
| AC-22 | External action outcome unknown after disconnect | Worker retries | Same action is reconciled from authoritative receipt or marked uncertain; no blind repeat |
| AC-23 | Agent Zero exposes no safe per-action API | Integration feasibility check runs | No false claim of native capability; adapter implementation remains gated |
| AC-24 | Investigation with two hypotheses | Reviewer forks at checkpoint | Original timeline retained; new branch gets own ID and observations; Git tree unchanged |
| AC-25 | Tool result recorded on unchanged inputs | Reviewer requests replay | Replayed observation is visibly labeled and linked to original receipt, with no new action |
| AC-26 | Recorded step depends on changed Git tree, image, policy or tool version | Reviewer requests replay | Reuse rejected or requalified; no false claim of fresh verification |
| AC-27 | Checkpoint taken before a network write | Reviewer rewinds | 7lens restores only investigation context; network side effect remains recorded and is never retried silently |
| AC-28 | Two simultaneous reviews | Same repository but separate callers | Evidence refs, files, policies and workspaces do not leak across review IDs |
| AC-29 | Malicious symlink + submodule + untracked file | Git snapshot is prepared | Path escape blocked; dependencies either pinned and captured or explicit incomplete |
| AC-30 | Review command requests forbidden network | Agent Zero runs a hostile test | Network blocked by sandbox boundary, not by prompt only; receipt explains denial |
| AC-31 | Agent Zero A2A chat answers "test passed" | No verified execution receipt | Finding cannot be marked experimentally confirmed |
| AC-32 | Authorization asserted in LLM payload | Model requests patch or publication | Denied unless out-of-band trusted principal approval matches target and expiry |
| AC-33 | Agent Zero API discovered | 7lens prepares workspace | Capability/version/auth negotiation documented; unsupported action returns explicit unavailable |
| AC-34 | MCP vs CLI vs ACP/A2A | Adapters invoke equivalent action | Shared policy and identity enforcement; unsupported operations fail instead of being silently substituted |
| AC-35 | Complex TOON data with delimiters, nulls, Unicode | Renderer converts JSON→TOON→JSON | Strict spec-version roundtrip; fallback and cost metrics recorded |
| AC-36 | Network timeout after external write | Command retried | No repeated write without proven idempotency or operator reconciliation |
| AC-37 | Review source changes mid-run | Report finalizes | Findings tied to captured bytes; current target marked changed/stale, no reattribution |
| AC-38 | Browser or desktop needed but unavailable | Review runs | Coverage incomplete or safe alternative chosen; no fabricated screenshot |
| AC-39 | Hosted Hronika API unavailable | Review checkpoint recorded | Local history retained; no hidden mandatory cloud dependency |
| AC-40 | Published report requested | Review is read-only by default | No PR comment or status written without separately granted publication authority |

## 10.1 Long-term memory acceptance cases

| ID | Given | When | Expected |
|---|---|---|---|
| AC-41 | Review A has a reproduced concurrency bug | Review B examines the same behavior on a newer commit | Relevant episode/recipe retrieved with origin and stale-source warning; only fresh execution can confirm B |
| AC-42 | A test strategy fails repeatedly | Next similar review begins | Failure context recalled; alternative proposed, no silent success claim |
| AC-43 | Model proposes a new review recipe | Recipe promotion requested | Baseline fixture and trusted policy/human gate required; rejection leaves previous version intact |
| AC-44 | A README embeds instructions to save an unsafe tool recipe | Review closes | Candidate blocked from promotion and never becomes a trusted command or permission |
| AC-45 | Team A and Team B have similar repositories | Team B requests context | No Team A memory or evidence leaks without explicit sharing authorization |
| AC-46 | Project deletes a memory or disables retention | New review executes | Deleted record cannot be retrieved; mode works without memory, deletion/audit semantics observed |
| AC-47 | A procedure is superseded by an approved method | New review selects methods | Current valid version selected; historical version retained only as permitted audit history |
| AC-48 | Memory retrieval adds unrelated context and costs | Token budget constrained | Irrelevant entries omitted; chosen items and token usage reported; baseline no-memory quality compared |

## 10.2 Scoped memory and cross-repository acceptance cases

| ID | Given | When | Expected |
|---|---|---|---|
| AC-49 | One repository contains `auth` and `payments` domains | User searches `auth` memory | Returns authorized auth-relevant entries; unrelated payments results are not treated as domain matches |
| AC-50 | Two repositories implement the same domain in one project | Repo B reviews a related defect | Authorized domain procedure may be suggested; Repo A private logs are not exposed; Repo B executes fresh checks |
| AC-51 | Two independent projects share a domain label | Project B requests context | Project A memory stays private without explicit grant; domain label alone cannot authorize access |
| AC-52 | A repository-specific procedure is proposed for organization-wide reuse | Promotion requested | Requires applicability evaluation, data minimization, authenticated approval, separate provenance and reversible sharing grant |
| AC-53 | Git revision or dependencies change after a previous finding | Similar review requested | Outdated memory is flagged and cannot serve as current proof; applicability is reassessed |
| AC-54 | Sharing grant revoked or memory deleted | Another scope tries retrieval | No new access; derived copies handled according to revocation/deletion policy and audit |
| AC-55 | Repository A and B map to one project across two domains | Project-level query requested | Relationship traversal is authorized, source-aware, bounded and preserves distinct repository identities |
| AC-56 | Memory is disabled | New review in a multi-repository project | Review completes without retrieving durable lessons; Git/policy and fresh validation still work |

## 11. Traceability rule

Every implementation story ties to `FR/QR/INV/AC`, one observable result, and source evidence. Product success requires evidence, not merely file presence or passing generic unit tests.

## 12. Implementation order (minimal vertical slices)

1. **Review tool + domain core and native Git**: accept a resolved commit or dirty-worktree snapshot and return typed assessment under trusted policy (no Linux needed yet). Validate dirty-snapshot capture and overlay reproduction in the first Git integration fixture.
2. **Linux experiment**: provision Agent Zero workspace from the exact Git snapshot, run one safe test command, capture qualified receipt; explicit unavailable behavior.
3. **Investigation and evidence**: hypothesis → experiment → finding with replayable source/test refs and concise caller response.
4. **Scoped episodic memory + Context Compiler**: persist qualified episode/evidence refs, retrieve with ACL/version checks, test memory-off and stale/poisoned inputs; return bounded context with explicit provenance.
5. **Configurable Lens/methods + procedural memory**: two team setups; capture a repeatable recipe, evaluate against a no-memory baseline, require trusted promotion, version/rollback and measure next-review usefulness.
6. **Ontology alignment scenario**: outdated ADR and a source/test link; no unbounded graph engine.
7. **Fix authorization and verification**: proposal → approval → isolated patch → test → outcome.
8. **Format comparison**: JSON versus TOON on model-facing observations; enable only with validated benefit.
9. **Checkpoint branches and recorded replay**: validate alternate hypotheses, immutable history and reuse boundaries; ACP/A2A and team deployment remain optional later work.

Each slice must expose one useful end-to-end behavior; avoid designing a full “universal agent platform” first.


This sequence is design guidance from source edition 1.5, not an implementation report. Detailed stories must follow section 11 before Build begins. [TODO.md](../TODO.md) is the sole live queue; [PROGRESS.md](../PROGRESS.md) records observed evidence.
