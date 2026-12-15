# 7lens observed evidence

## 2026-12-15: ETF v1.5 documentary baseline

Scope: six ZIP documents imported into canonical Tak-style roles, documentation governance and navigation updated, existing runtime source unchanged. The ZIP's implementation-order section is retained in SPEC rather than duplicated in architecture. Historical root documents and `docs/legacy-architecture.md` retain their content below a new-product navigation notice.

Sources actually read:

- `7lens-ETF-memory-domain-v1.5.zip`, six Markdown members.
- 7lens base revision `79826c7a84afa4ea774d2e7c13a0fbe928d7f131`.
- Tak revision `20ac235d756f7ea192bbd5cf427056c2459395c8`: `docs/`, `AGENTS.md`, `AI_USAGE.md`, `README.md`, and `REVIEW.md`.

Observed acquisition: initial GitHub web/clone/API attempts failed due to access or DNS errors. `git ls-remote` and subsequent `git fetch` succeeded for both repositories. Only `main` existed remotely for 7lens; local `develop` was initialized at the unchanged base before the documentary commit. One task branch, `docs/etf-v1.5-baseline`, carries this deliverable.

Verification results are recorded below after execution. Runtime tests and live integration probes are NOT RUN: this deliverable changes documentation only. No claim is made that the new design is implemented, technically qualified or released. Original source citations are retained without independent revalidation.

The previous `docs/architecture.md` was renamed to `docs/legacy-architecture.md` to avoid a case-only collision with the canonical `docs/ARCHITECTURE.md`. Its original content is preserved; CLAUDE.md points to that historical path and delegates new-product guidance to AGENTS.md.

Observed checks:

- `python3 /tmp/check-7lens-docs.py`: PASS. Six source-content comparisons after declared editorial transformations; unchanged nine-slice relocation; source archive SHA-256; 57 local Markdown targets/anchors; documentation-only tracked diff; historical document body preservation; case-insensitive path uniqueness. The inspection script is temporary tooling, not a new product test or runtime dependency.
- Initial `git diff --check`: PASS for tracked changes only. Staged `git diff --cached --check` then reported trailing whitespace inherited from Markdown hard breaks in the newly imported ZIP files. Replaced the two-space hard-break syntax with explicit backslash hard breaks, preserving rendered line breaks. The staged check is rerun after this correction.
- Runtime tests: NOT RUN, no runtime source changes.
- Mermaid rendering and external citation validation: NOT RUN; no rendering or external factual qualification claim.

- Final `python3 /tmp/check-7lens-docs.py`: PASS after hard-break syntax correction, including all six source comparisons and 57 local targets/anchors.
- Final `git diff --cached --check`: PASS after staging the imported files.

Human review, technical acceptance and release readiness remain pending.
