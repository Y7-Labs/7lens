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

## 2026-12-15: replace the published documentation site

The owner requested that the old documentation website be taken down and replaced by a small HTML presentation of 7lens, its context and current status. The previously published page still served the old documentation application and `/7review/` asset links after its source was removed.

Prepared a standalone `site/index.html`, using the product brief and specification for content. It explicitly states that implementation has not started. No JavaScript, webfonts, framework, package manager or external asset is required. A dedicated GitHub Pages workflow uploads only `site/`, replacing the former documentation artifact. Official action tags were resolved through the GitHub API and pinned to commit hashes.

Observed verification:

- `node /tmp/check-7lens-page.mjs`: PASS in headless Chrome at widths 1440, 390 and 320 pixels. No horizontal overflow; a single main heading; status statement present; section links resolve; no scripts or external assets.
- Desktop and mobile screenshots inspected: PASS, readable and responsive layout.
- Python inspection: PASS for linked GitHub document paths, workflow YAML, main-only deployment and an artifact containing only `site/index.html`.
- Product design and specification content unchanged.
- Runtime tests: NOT RUN, no product runtime exists. Checks above concern only the presentation and publication setup.

Publication is performed through a task PR to `develop`, then a separate promotion to `main`, retaining commits without squash. The live page and former documentation routes must be checked after deployment before reporting replacement complete.

The owner subsequently requested the simpler public status "Implementation in progress". Updated the page, README and live queue accordingly. This is a project-status statement, not a claim that a particular runtime capability or release has passed acceptance.


## 2026-12-15: complete the project presentation

The first static presentation deployed successfully through GitHub Actions run 49435036742. The owner then requested a fuller description of reproduction, remediation and improvement across reviews. Reread the product journeys, seven review levels, memory contracts, domain behavior and execution/Git boundaries. Updated the headline, introduction, metadata and planned-capability summary to cover the complete workflow, including evaluated learning, authorized fixes, regression verification, source freshness, team policies and budgets. README positioning is aligned; legacy references remain confined to its existing section. No normative product document changed.

Observed follow-up verification: headless Chrome layout/DOM checks passed again at 1440, 390 and 320 pixels after the content expansion; desktop and mobile screenshots inspected. `git diff --check` passed. Live initial presentation returned HTTP 200; `/7lens/docs/intro`, `/7review/docs/intro` and the former JavaScript asset returned HTTP 404. GitHub description now also names reproduction, authorized remediation, verification and learning. The refined text is published through the same task branch and a separate main promotion.
