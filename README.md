# Project 26 — Review and Evidence Repository

Public review evidence for Project 26, P01 (Enterprise foundation and scoped projects).
This repository is separate from the application source repository. It is the
final consolidated P01 completion evidence package for independent review.

## Application source repository

- Repository: https://github.com/abhay-rabaniyos/project-26-crm-migration
- Branch: `main`
- Visibility: public
- Exact tested implementation commit:
  `0cb1818f4f9776ee24d38a1d30ff340d926ab9e4`
- Current application `main` (docs/evidence-only update after tested commit):
  `baed47914d3949c967bd693f8dd0393105b83cc9`
- Commit references: [`APPLICATION_COMMITS.md`](APPLICATION_COMMITS.md)

The application repository preserves full existing Git history, including the
accepted AA008 baseline, P00 adoption, P01-W01 and the previous P01 backend work.

## Final P01 completion report

The consolidated report is at
[`docs/phase-evidence/P01/P01_COMPLETION_REPORT.md`](docs/phase-evidence/P01/P01_COMPLETION_REPORT.md).
It covers source identity, implementation W01-W04, validation commands and
results, UI evidence, Repomix, gap and customer-question reconciliation, and
final status distinctions. No owner acceptance is claimed and P02 is not started.

## Latest sanitized Repomix

Generated from a clean `git archive` of application commit
`0cb1818f4f9776ee24d38a1d30ff340d926ab9e4` with `repomix@1.19.0`.

| Field | Value |
| --- | --- |
| File | [`repomix/repomix-output.xml`](repomix/repomix-output.xml) |
| SHA-256 | `07972d3130548b9316442316176df5a7415e55ba4eaf64d29533a6cb865571cb` |
| Size | 507,423 bytes |
| Tracked files at tested commit | 191 |
| Files included | 82 |
| Included paths outside tested commit | 0 |
| Missing paths within selected coverage | 0 |
| Coverage manifest | [`repomix/REPOMIX_MANIFEST.csv`](repomix/REPOMIX_MANIFEST.csv) |
| Summary | [`repomix/REPOMIX_SUMMARY.json`](repomix/REPOMIX_SUMMARY.json) |
| Generation log | [`repomix/repomix-generation.log`](repomix/repomix-generation.log) |
| Manifest log | [`repomix/manifest-generation.log`](repomix/manifest-generation.log) |

Repomix security check flagged and excluded `.env.example`. The file has
placeholders only (`POSTGRES_PASSWORD=` empty; `CHANGE_ME_LOCAL_ONLY` in the
example URL) and is separately reviewable in Git. Its exact blob SHA-256 at the
tested commit is `1343e443be690c1d30140a161a7a1ca4ef99a75903c8bd82fce5eb5204422da2`.
`frontend/package-lock.json` and the binary guide PDF are default/explicit
exclusions and were verified separately. Documentation and phase evidence are
excluded from the code snapshot and are stored in `docs/` here. Local `.env`,
`P001/`, `md_files/`, dependencies, build output and caches were never committed.

## Evidence contents

| Path | Content |
| --- | --- |
| `docs/phase-evidence/P00/` | Accepted P00 baseline evidence, 9 baseline scenarios, API characterization and baseline screenshots |
| `docs/phase-evidence/P01/P01_COMPLETION_REPORT.md` | Consolidated P01 completion report |
| `docs/phase-evidence/P01/validation/` | Completion validation matrix, P00 scenario reconciliation, restart validation JSON and prior W01/W02-W04 matrices |
| `docs/phase-evidence/P01/ui/` | 10 P01 role-workspace screenshots and walkthrough/API-UI parity JSON |
| `docs/phase-evidence/P01/logs/` | Backend 97-test log, 33-test P00 regression log, frontend build log, actual API restart log, UI log and Repomix logs |
| `docs/phase-evidence/P01/repomix/` | Repomix snapshot and source coverage manifest at exact tested commit |
| `repomix/` | Latest sanitized Repomix, coverage manifest, summary and generation logs for exact tested commit `0cb1818` |
| `docs/gap-analysis/GAP_REGISTER.csv` | Canonical gap register with reviewer observations reconciled (GAP-P01-01..14) |
| `docs/Customer_Validation_Queue/` | Open P00 and P01 owner questions (CQ-P01-01..04 remain OPEN) |
| `docs/DATABASE_SETUP.md` | PostgreSQL setup, migrations 0001-0004, identity, grants, lifecycle, endpoints and workspace setup |
| `docs/REPO_LINKAGE.md` | Revision and evidence linkage record |
| `APPLICATION_COMMITS.md` | Application commit references and validation results |

## Consolidated validation status

| Validation | Evidence | Result |
| --- | --- | --- |
| Full backend suite at tested commit | `docs/phase-evidence/P01/logs/pytest-p01-completion-full.log` | 97 passed, 1 nonblocking deprecation warning, exit 0 |
| Accepted P00 regression | `docs/phase-evidence/P01/logs/pytest-p00-regression-final.log` | 33 passed, exit 0 |
| Frontend production build | `docs/phase-evidence/P01/logs/frontend-build-p01-completion.log` | `tsc && vite build` passed, exit 0 |
| Clean and repeat migrations | `docs/phase-evidence/P01/logs/api-restart-validation.log` | 0001-0004 applied then all SKIPPED; 10 tables, 77 constraints, 8 triggers |
| Actual API process restart | `docs/phase-evidence/P01/validation/P01_RESTART_VALIDATION.json` | PASS: archived state, workflow, approved draft, approval digest, summary and audit retained in fresh process |
| Role-based UI walkthrough | `docs/phase-evidence/P01/ui/P01_UI_WALKTHROUGH.json` | 9 steps PASS, 10 screenshots, 0 JavaScript console errors, API-UI parity confirmed |
| Nine P00 scenarios | `docs/phase-evidence/P01/validation/P01_P00_SCENARIO_RECONCILIATION.csv` | 3 seeds + 6 fixtures = 9 PASS |
| V01-01 tenant/project isolation | `docs/phase-evidence/P01/validation/P01_COMPLETION_VALIDATION_RESULTS.csv` | PARTIAL: worker isolation NOT_RUN (no worker), export isolation NOT_RUN (no export; IG-06 deferred to P08) |
| V01-02 authorization and reviewer independence | Completion validation CSV and backend tests | PASS |
| V01-03 lifecycle, persistence and workspace | Completion validation CSV, restart JSON and UI JSON | PASS |
| V01-04 AA008 intelligence preservation | Completion validation CSV and scenario reconciliation CSV | PASS |

## Screenshots and UI boundary

P01 role-workspace screenshots are in `docs/phase-evidence/P01/ui/` and cover
analyst overview, analysis/draft, reviewer pending and approval audit, admin
active and archived retained evidence, operator read-only, unassigned ADMIN
denied, project create, and the separate legacy AA008 advisory demo. The
frontend is a minimum role-first shell and never the authorization authority.
P00 baseline screenshots remain in `docs/phase-evidence/P00/ui/`.

## Open limitations

- Production authentication and multi-tenant selection remain open
  (CQ-P01-01, CQ-P01-04; GAP-P01-02, GAP-P01-04).
- Background worker not implemented; worker isolation remains NOT_RUN
  (GAP-P01-03).
- No export endpoint in P01; export isolation deferred to P08 per IG-06.
- Full independent Repomix content reconciliation remains for the reviewer
  (GAP-P01-13).
- Dependency deprecation warning recorded for maintenance (GAP-P01-12).
- The FDE repository remains private; these two public personal repositories
  provide the application source and review evidence.
