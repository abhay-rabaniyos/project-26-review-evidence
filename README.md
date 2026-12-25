# Project 26 — Review and Evidence Repository

Public review evidence for Project 26, P01 (Enterprise foundation and scoped
projects). This repository is separate from the application source repository.

## Application source repository

- Repository: https://github.com/abhay-rabaniyos/project-26-crm-migration
- Branch: `main`
- Visibility: public
- Exact tested application commit for P01-W02..W04:
  `9948fb2f41713a500e2f1a8ff59b17b18d70be67`
- File: [`APPLICATION_COMMITS.md`](APPLICATION_COMMITS.md)

The application repository preserves the existing Git history, including the
accepted baseline and the P01-W01 commits. All implementation, migrations,
tests and configuration templates are pushed there.

## Latest sanitized Repomix

Generated from a clean `git archive` of application commit
`9948fb2f41713a500e2f1a8ff59b17b18d70be67` with `repomix@1.19.0`.

| Field | Value |
| --- | --- |
| File | [`repomix/repomix-output.xml`](repomix/repomix-output.xml) |
| SHA-256 | `5b1df36774d878422f27761e19ef300d02c72bb9e1f0680b801d07ede871464b` |
| Size | 371,488 bytes |
| Files included | 74 of 159 tracked files at the tested commit |
| Coverage manifest | [`repomix/REPOMIX_MANIFEST.csv`](repomix/REPOMIX_MANIFEST.csv) |
| Summary | [`repomix/REPOMIX_SUMMARY.json`](repomix/REPOMIX_SUMMARY.json) |
| Generation log | [`repomix/repomix-generation.log`](repomix/repomix-generation.log) |

Repomix's security check flagged and excluded `.env.example`. That file has
placeholders only and was verified separately: SHA-256
`1343e443be690c1d30140a161a7a1ca4ef99a75903c8bd82fce5eb5204422da2`.
No real secret or customer data is in this repository. Documentation and phase
evidence are excluded from the code snapshot and are stored separately here.

## Evidence contents

| Path | Content |
| --- | --- |
| `docs/phase-evidence/P00/` | Accepted P00 baseline evidence, API characterization, screenshots and validation results |
| `docs/phase-evidence/P01/` | P01 implementation reports, logs, evidence manifests, validation CSVs and W01 Repomix history |
| `repomix/` | Latest sanitized Repomix for application commit `9948fb2` with coverage manifest |
| `docs/gap-analysis/GAP_REGISTER.csv` | Current gap register at the tested application commit |
| `docs/Customer_Validation_Queue/` | Open P00 and P01 owner questions |
| `docs/DATABASE_SETUP.md` | Local PostgreSQL setup and P01 backend workspace behavior |
| `docs/REPO_LINKAGE.md` | Revision and evidence linkage record |
| `APPLICATION_COMMITS.md` | Exact application commit references and test results |

## Validation status

| Validation | Evidence | Result |
| --- | --- | --- |
| P00 regression | `docs/phase-evidence/P01/logs/pytest-p00-regression.log` | 33 passed |
| P01-W01 tested commit | `docs/phase-evidence/P01/logs/pytest-p01-full-at-tested-commit.log` | 63 passed on `2ba9cbb` |
| P01-W01..W04 latest full suite | `docs/phase-evidence/P01/logs/pytest-p01-w02-w04-full.log` | 81 passed on real PostgreSQL, exit 0 |
| Migrations 0001 and 0002 | `docs/phase-evidence/P01/logs/migration-cli-0002.log` | Clean apply, repeat skip, 10 tables, 71 constraints |
| V01-02, V01-03, V01-04 | `docs/phase-evidence/P01/validation/P01_W02_W04_VALIDATION_RESULTS.csv` | PASS |
| V01-01 | `docs/phase-evidence/P01/validation/P01_W01_VALIDATION_RESULTS.csv` and `P01_W02_W04_VALIDATION_RESULTS.csv` | PARTIAL: worker bypass not testable because no worker exists |

## Screenshots and UI boundary

P00 synthetic UI baseline screenshots are in `docs/phase-evidence/P00/ui/`.
P01-W01..W04 made no frontend or UI change. No P01 screenshot or new UI claim
is made. Role workspace UI belongs to later authorized UI work.

## Open limitations

- Production authentication and tenant selection are open (CQ-P01-01,
  CQ-P01-04).
- Worker isolation remains open (GAP-P01-03).
- The FDE repository remains private; these two public personal repositories
  provide the application source and review evidence.

## Current application main head

Application `main` is at `d7bfbf3d014380ae144d3e2b7cec5e76a25d452b`, a docs-only
gap register update after tested source commit
`9948fb2f41713a500e2f1a8ff59b17b18d70be67`. The latest Repomix above is for
the exact tested source commit. The updated gap register is included at
`docs/gap-analysis/GAP_REGISTER.csv`.

## Current application main head

Application `main` is at `d7bfbf3d014380ae144d3e2b7cec5e76a25d452b`, a docs-only
gap register update after tested source commit
`9948fb2f41713a500e2f1a8ff59b17b18d70be67`. The latest Repomix above is for
the exact tested source commit. The updated gap register is included at
`docs/gap-analysis/GAP_REGISTER.csv`.
