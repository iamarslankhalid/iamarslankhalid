# GitHub Profile README portfolio tasks

**Owner** Muhammad Arslan Khalid ([GitHub profile](https://github.com/iamarslankhalid))

**Portfolio work order** 6 of 6

Verify historical claims against the current checkout. Complete work in small, reviewable changes and get approval for one repository and one PR scope at a time.

## Current status and next checks

Complete the project reviews first, then update the profile using evidence from the verified repositories. Confirm the preferred public job title, whether to mention the current employer, and which achievements or portfolio materials may be shared.

## Project work and acceptance

**Repo:** https://github.com/iamarslankhalid/iamarslankhalid (verify exact profile README repo path in cloned account)  
**Portfolio purpose:** Direct recruiters to the most credible, current work.

### P1 — Rewrite for clarity

- [ ] Open with **Muhammad Arslan Khalid — Data & AI Engineer** or the owner's confirmed preferred title. Public resume variants say Data Scientist / AI Engineer / Data & AI Engineer at UBL; **confirm official title**.
- [ ] Use a compact professional intro that integrates analytics, applied ML, APIs and AI applications; avoid exaggerated seniority or invented years of production experience.
- [ ] Pin/link **ThyroLens**, **ACELT**, **ACELT Admin**, **Codex AI Technical Assessment**, and **SMS Spam Classifier**, ranking by relevance to the desired AI/ML role.
- [ ] For each highlight add a problem statement, verified tech stack, owner's contribution and link. Pair ACELT mobile with admin panel rather than presenting them as unrelated.
- [ ] Add concise skills categorized by Analytics, ML/NLP, GenAI, APIs/Backend, App Development and Tooling. Don't list tools not supported by code or experience.
- [ ] Include LinkedIn, GitHub and optionally a professional email **only if owner wants it public**.
- [ ] Add achievements with verification (ACELT Open House award; ACM leadership); no unverified logos or badges.
- [ ] Use a manageable number of visuals; fix broken image URLs, dark/light-mode contrast, and stale widgets; prioritize accessibility.
- [ ] Set repository descriptions/topics and pin chosen projects via GitHub settings (user action may be required).

### P2 — Consistency audit

- [ ] Align repo names, project status, timelines and metrics across GitHub, LinkedIn and different resumes, without changing factual job titles without confirmation.
- [ ] Fix broken links and spelling; avoid public mention of confidential banking projects or internal systems.
- [ ] Consider a portfolio landing-page project summary, but only if it meaningfully adds value over the profile README.

**Acceptance:** a recruiter can understand your specialization and open your best three projects in under one minute.

## Working instructions

### Scope for each pass

Start each repository with discovery, documentation, safe setup, and baseline verification. Use the project-specific implementation instructions for inspection and scoping during that pass. Get owner approval before adding features, retraining or replacing models, changing APIs, schemas, authorization, security rules, or deployment, or altering live services. If you confirm a credential exposure or an authorization issue, report the redacted finding promptly and flag any owner-side rotation or access action. Run security and integration checks against local mocks, emulators, and synthetic data where appropriate.

### Working practices

1. **First audit, then edit.** Read repository tree, README, dependency manifests, entry points, notebooks, tests, workflows, `.gitignore`, configuration and commit history. Produce a concise `AUDIT.md` or PR description containing: existing behavior; documentation gaps; reproducibility failures; security/privacy risks; and proposed changes. Label observations `Verified`, `README claim only`, `Needs owner confirmation`, or `Optional proposal`.
2. **Small pull requests.** Start with documentation and safe configuration; isolate refactors, new features, and model retraining in separate PRs. Never force-push, delete history, or publish secrets/data without approval.
3. **Do not fabricate.** No made-up screenshots, demo URLs, badges, accuracy values, latency, production readiness, security guarantees, or integration claims. If the feature is missing, describe it as proposed work or omit it from the public README.
4. **Preserve behavior.** Do not replace model artifacts, change preprocessing, rewrite Flutter/React components, migrate the database, or modify API contracts merely to improve the README.
5. **Validation.** Run available lint, test, build, notebook-reproduction, and smoke-test commands where possible. Record exact command, environment, exit code and limitations. If dependencies/services/credentials are missing, mark checks `Not run` with explanation rather than marking them passed.
6. **Safety and security.** Search tracked files for tokens/passwords, personal data, Firebase service credentials, real patient data and unlicensed datasets. Never echo any found secret into logs/reports. Recommend rotation and history-removal consultation if discovered. Do not upload data or push without approval.
7. **Respect provenance.** Identify which assets and results come from public datasets, notebooks, projects or user-provided sources; include attribution/license if verified. Do not add a license without owner consent.
8. **Finish every PR with:** change summary, verification evidence, screenshots (only if genuine), risks, manual follow-up steps, and an owner sign-off checklist.

### Standard README structure (adapt; don't pad)

- Clear project name and one-sentence value proposition
- Project status (prototype / research / actively maintained / archived — verify with owner)
- Problem and intended audience
- Key **implemented** features
- Architecture / data flow diagram **verified against code**
- Tech stack and versions (from manifests)
- Requirements, installation, environment setup with placeholder names only
- Local run instructions and verified commands
- Example input/output using synthetic or permitted data
- Tests and reproducibility instructions
- Methodology and evaluation (when relevant), with splits and limitations
- Screenshots / demo (real, redacted, with working links)
- Privacy/security and other domain-specific limitations
- Folder structure (generated from repo, not guessed)
- Credits/data license, author link, optional next steps

### Execution phases across the portfolio

| Priority | Phase | Goal | Completion gate |
|---|---|---|---|
| P0 | Discovery and security audit | Inventory actual files and claims and report redacted findings | Evidence table; no leaks or unsafe automatic changes |
| P1 | Honest documentation | Readable README and setup steps | Newcomer understands scope and can follow setup |
| P1 | Reproducibility | Dependencies, paths, versions, sample config | Clean-environment build/run attempted and documented |
| P2 | Quality assurance | Tests, CI, lint, edge cases | Tests run or missing prerequisites documented |
| P2 | Presentation | Genuine screenshots, diagrams, pinned repos | Media reflects actual application/data |
| P3 | New engineering features | Only after owner approves | Separate tracked issues/PRs and acceptance criteria |

---

## Cross-repository quality rubric (agent must report per repo)

Score each **after** inspection as `Complete / Partial / Missing / Not applicable / Blocked`, with evidence path.

| Criterion | Evidence to capture |
|---|---|
| Accurate project scope | README claims mapped to file/function/screenshots |
| Quickstart | Environment and actual commands tested |
| Reproducible evaluation | Dataset, seed, split, metric code and artifact version |
| Tests | Command, number/result, current limitations |
| CI | Workflow path and actual run status (do not guess) |
| Secrets/privacy | Sensitive paths assessed; findings redacted |
| Architecture | Diagram agrees with implementation |
| Screenshots/demo | Genuine visuals/links and privacy review |
| Accessibility | Alt text, headings, mobile readability where applicable |
| Maintenance | Dependencies, version notes, known issues |

### Suggested pull request batches

1. **PR 1: README + repository metadata** (per repo; low risk)
2. **PR 2: local setup and reproducibility fixes** (dependencies/config/docs)
3. **PR 3: tests and CI** (only after observing current code)
4. **PR 4: refactor or feature** (requires approval and user-visible change log)

### Required agent report format

For each repository, return:

```text
Repository:
Commit/branch audited:
Verified existing capabilities (file:line):
Unverified README/resume claims:
Risk findings (redacted):
Changes made (file paths):
Commands run + results:
Commands not run + why:
Screenshots/demo verification:
Potential breaking changes:
Owner questions/approvals required:
Suggested next PR:
```

---

## Copy-and-paste handoff prompt

> Maintain my GitHub portfolio at github.com/iamarslankhalid using this repository's PORTFOLIO_TASKS.md. Work in this checkout and coordinate changes with linked repositories where the project shares a contract. Inspect the checkout and produce an evidence-based audit. On a new branch, implement the documentation and safe setup items supported by the code in small, reviewable commits, then run baseline verification. Use the corresponding project instructions for engineering changes only after I approve that scope. Verify features, metrics, award evidence, screenshots, test outcomes and production claims before publishing them. Keep private data and credentials out of all outputs. Report exact verification results using the report format above and list any decisions I need to make. Stop before pushing, merging, deploying, or making destructive changes unless I explicitly authorize them.

**Reminder:** Website content can change. Always audit the specific cloned commit before execution. This plan is portable and safe to pass to a future coding agent, but does not grant permission to push, deploy, publish data, or alter production systems.
