# Project 26 — Review and Evidence Repository

Public review evidence for Project 26, currently **P03 — Schema discovery and
profiling**. This repository is separate from the application source
repository. It contains the latest submitted phase evidence (P03) and the
retained P00/P01/P02 evidence history.

## Application source repository

- Repository: https://github.com/abhay-rabaniyos/project-26-crm-migration
- Branch: `main`
- Visibility: public
- Approved P03 starting revision:
  `65f27c05f6998beaafeeaddf7993f632622d9e7c`
- Exact P03 tested implementation commit:
  `89c4aecbb0934858039fb1c82a218e681d59d458`
- Current application `main` (docs/evidence-only update after tested commit):
  `19a937e2b994c489159e12dd30bcdacbdbf42081`
- Commit references: [`APPLICATION_COMMITS.md`](APPLICATION_COMMITS.md)

The application repository preserves full existing Git history, including the
accepted AA008 baseline, P00 adoption, P01 work, P02 implementation and P03
implementation.

## P03 completion report

The P03 report is at
[`docs/phase-evidence/P03/P03_COMPLETION_REPORT.md`](docs/phase-evidence/P03/P03_COMPLETION_REPORT.md).
It covers starting and tested commits, governing documentation provenance and
checksums, owner decision dispositions, P03-W01..W04 implementation summary,
the RF-P02-03 closure evidence, validation commands and results, database
counts and migration evidence, discovery workspace screenshots and role
journey, Repomix coverage, gap register and Customer Validation Queue updates,
and explicit limitations.

P03 is submitted for owner review. No owner acceptance of P03 is claimed and no
P04 work is authorized or started.

## Latest sanitized Repomix

Generated from a clean `git archive` of application commit
`89c4aecbb0934858039fb1c82a218e681d59d458` with `repomix@1.19.0`.

| Field | Value |
| --- | --- |
| File | [`repomix/repomix-output.xml`](repomix/repomix-output.xml) |
| SHA-256 | `918643fa1512bc5dfcf2367d24aa4e680c5d132a170d3b123d947b2defe60830` |
| Size | 951,630 bytes |
| Tracked files at tested commit | 253 |
| Files included | 109 |
| Included paths outside tested commit | 0 |
| Missing paths within selected coverage | 0 |
| Coverage manifest | [`repomix/REPOMIX_MANIFEST.csv`](repomix/REPOMIX_MANIFEST.csv) |
| Summary | [`repomix/REPOMIX_SUMMARY.json`](repomix/REPOMIX_SUMMARY.json) |
| Generation log | [`repomix/repomix-generation.log`](repomix/repomix-generation.log) |
| Manifest log | [`repomix/manifest-generation.log`](repomix/manifest-generation.log) |

Repomix security check flagged and excluded `.env.example` (placeholder-only
template, separately reviewable in Git).
`backend/fixtures/p02/synthetic_accounts_p02.xlsx` (binary synthetic fixture),
`frontend/package-lock.json` and the binary guide PDF are default/explicit
exclusions verified separately by SHA-256 in
`docs/phase-evidence/P03/repomix/P03_REPOMIX_MANIFEST.csv`. Local `.env`,
`P001/`, `md_files/`, dependencies, build output and caches were never
committed.

## Evidence contents

| Path | Content |
| --- | --- |
| `docs/phase-evidence/P00/` | Accepted P00 baseline evidence and baseline screenshots |
| `docs/phase-evidence/P01/` | Retained P01 completion evidence, 10 screenshots, logs, validation and Repomix |
| `docs/phase-evidence/P02/` | Retained P02 completion evidence, 6 screenshots, logs, validation and Repomix |
| `docs/phase-evidence/P03/P03_COMPLETION_REPORT.md` | P03 completion report |
| `docs/phase-evidence/P03/P03_DECISION_DISPOSITIONS_AND_PROVENANCE.md` | Approved baseline, documentation provenance, DEC dispositions and reference dispositions (REF-01 ADAPT, Astera ADOPT, Set 02 Discovery ADAPT) |
| `docs/phase-evidence/P03/validation/` | `P03_VALIDATION_RESULTS.csv` (20 checks) and `P03_DISCOVERY_VALIDATION.json` (19 checks, including RF-P02-03 closure) |
| `docs/phase-evidence/P03/ui/` | 5 P03 discovery-workspace screenshots and walkthrough/API-UI parity JSON |
| `docs/phase-evidence/P03/logs/` | 115-test backend log, 33-test P00 log, frontend build log, discovery validation log, UI logs, Repomix logs, tested commit and pip freeze |
| `docs/phase-evidence/P03/repomix/` | Repomix snapshot, coverage manifest, summary at exact tested commit |
| `docs/phase-evidence/P03/source/instructions_sha256.txt` | Governing documentation version/file checksums under owner-approved provenance mechanism |
| `docs/phase-evidence/P03/P03_EVIDENCE_MANIFEST.csv`, `SHA256SUMS` | Evidence manifest (31 entries) and checksums |
| `repomix/` | Latest sanitized Repomix, coverage manifest, summary and generation logs for exact tested commit `89c4aec` |
| `docs/gap-analysis/GAP_REGISTER.csv` | Canonical gap register with inherited P00/P01/P02 rows plus P03 rows `GAP-P03-01..08` (RF-P02-01..04 canonicalized; GAP-P03-03 closed) |
| `docs/Customer_Validation_Queue/` | Open P00, P01, P02 and P03 owner questions (`CQ-P03-01..06` OPEN) |
| `docs/DATABASE_SETUP.md` | PostgreSQL setup, migrations 0001-0006, connector and discovery workspace endpoints and configuration |
| `docs/REPO_LINKAGE.md` | Revision and evidence linkage record |
| `APPLICATION_COMMITS.md` | Application commit references and validation results |

## P03 validation status (developer-reproduced)

| Validation | Evidence | Result |
| --- | --- | --- |
| Full backend suite | `docs/phase-evidence/P03/logs/pytest-p03-full.log` | 115 passed, 1 inherited deprecation warning, exit 0 |
| Accepted P00 regression | `docs/phase-evidence/P03/logs/pytest-p00-regression.log` | 33 passed, exit 0 |
| Frontend production build | `docs/phase-evidence/P03/logs/frontend-build-p03.log` | `tsc && vite build` passed, exit 0 |
| Discovery, drift, masking and RF-P02-03 validation | `docs/phase-evidence/P03/validation/P03_DISCOVERY_VALIDATION.json` | 19/19 checks passed; 0001-0006 clean, repeat SKIPPED; 19 tables / 171 constraints / 23 triggers; restart retained rows beyond preview and profiles |
| Browser walkthrough | `docs/phase-evidence/P03/ui/P03_UI_WALKTHROUGH.json` | 5 steps PASS, 5 screenshots, 0 JS console errors, API-UI parity assertions passed |
| V03-01 | Validation CSV and tests | PASS — native PostgreSQL metadata and declared constraints preserved; CSV/XLSX constraints `UNKNOWN`; unsupported types flagged, not coerced |
| V03-02 | Validation CSV and tests | PASS — exact bounded statistics, deterministic replay, labelled sampled profiles, inferred keys not enforced, sensitive ranges redacted |
| V03-03 | Validation CSV and tests | PASS — schema hash changes, deterministic diffs and stale markers for dependent artifacts |
| V03-04 | Validation CSV and tests | PASS with limitation — default masked preview, audited analyst-only unmask, denials audited, scope tested, no raw export route; customer masking policy open (`GAP-P03-06`) |
| RF-P02-03 | Validation JSON and tests | CLOSED (developer evidence) — complete acquired rows available beyond preview, unchanged after source change and API restart, tenant isolation `404`; reviewer confirmation pending |

## Screenshots and UI boundary

P03 discovery-workspace screenshots are in `docs/phase-evidence/P03/ui/` and
cover empty workspace, analyst schema/profile/masked preview, schema drift and
stale markers, sanitized diff error state and reviewer read-only view. The
frontend is a navigation aid; the backend enforces every discovery action and
masking rule. Retained P02 and P01 screenshots are in their phase folders.

## Open limitations

- Independent reviewer reproduction of tests, Repomix reconciliation and visual
  review remains outstanding; all submitted results are developer-reproduced.
- Full-dataset profiling above 10,000 rows was not load-tested at scale
  (`P03_EXACT_ROW_LIMIT` default 10,000; `P03_SAMPLE_ROWS` default 1,000);
  sampled path is labelled non-exhaustive.
- Live customer schema, customer data and production connectivity are
  NOT_AUTHORIZED / NOT_RUN.
- Raw export capability is absent and deferred (`GAP-P03-05`).
- Customer masking/classification policy is provisional (`GAP-P03-06`).
- CSV/XLSX constraints remain `UNKNOWN` (`GAP-P03-07`).
- DEC-07 second domain and independent golden labels remain open
  (`GAP-P03-08`).
- RF-P02-01, RF-P02-02 and RF-P02-04 remain open accepted limitations
  (`GAP-P03-01`, `GAP-P03-02`, `GAP-P03-04`).
- P03 discussion URL and approved instructions repository SHA were not
  supplied; recorded as `NOT_PROVIDED_PENDING`.
- No customer or production deployment is authorized or claimed.
