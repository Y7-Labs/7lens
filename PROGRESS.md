# Observed work and evidence

## 2026-12-15: documentation-only product starting point

The owner clarified that the new product must start with the supplied documents alone. The earlier import incorrectly kept the previous implementation alongside the new specification and used the source archive's framework label as the design name. This reset corrects both issues on `docs/product-design-reset`, based on `ab57e83749894893c216f8d34e69a3aa6848bb29`.

Removed the previous source, tests, manifests, deployment, workflows, documentation site, examples, configuration and old specifications. Retained the six supplied design documents in the existing canonical documentary roles, plus the README and contribution guidance. Earlier files remain available in Git history.

7lens is the product name. Source edition 1.5 identifies the imported archive, not a released software version. The source filename and digest remain in the document index for traceability. Product requirements, acceptance identifiers and original technical validation gates are retained.

Observed checks and publication results are recorded below. Runtime tests are not applicable: this starting point contains no runtime implementation. No implementation, integration or release readiness is claimed.

Observed checks:

- `python3 /tmp/check-7lens-reset.py`: PASS. All six supplied document bodies preserved after declared filename, naming, stage-label, punctuation and hard-break adaptations; source archive digest and unchanged nine-slice relocation verified.
- Documentation-only tree: PASS, exactly 13 Markdown files; no source, package manifests, deployment files, workflows or old specifications remain.
- Local Markdown links and anchors: PASS, 60 targets.
- Product naming: PASS; the source framework label occurs only in the exact archive/member names used for provenance.
- `git diff --check`: PASS.
- GitHub description updated with `gh repo edit`, then verified with `gh repo view`.
- Runtime tests and integration probes: not applicable to this documentation-only starting point. Diagram rendering and original external citation revalidation: NOT RUN.

Publication is prepared as one commit and one pull request from `docs/product-design-reset` into `develop`. This correction does not merge or promote itself to `main`.
