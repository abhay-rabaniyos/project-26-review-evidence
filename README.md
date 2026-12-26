# Project 26 — Review and Evidence Repository

Public review evidence for Project 26, currently **P02 — Connector contracts
and safe snapshot acquisition**. This repository is separate from the
application source repository. It contains the latest submitted phase evidence
(P02) and the retained P00/P01 evidence history.

## Application source repository

- Repository: https://github.com/abhay-rabaniyos/project-26-crm-migration
- Branch: `main`
- Visibility: public
- Approved P02 starting revision:
  `baed47914d3949c967bd693f8dd0393105b83cc9`
- Exact P02 tested implementation commit:
  `d6c5e2ef674584df9b7bcd71161ba09e271be9df`
- Current application `main` (docs/evidence-only update after tested commit):
  see the P02 completion comment and repository head
- Commit references: [`APPLICATION_COMMITS.md`](APPLICATION_COMMITS.md)

The application repository preserves full existing Git history, including the
accepted AA008 baseline, P00 adoption, P01 work and P02 implementation.

## P02 completion report

The P02 report is at
[`docs/phase-evidence/P02/P02_COMPLETION_REPORT.md`](docs/phase-evidence/P02/P02_COMPLETION_REPORT.md).
It covers starting and tested commits, governing documentation provenance and
checksums, owner decision dispositions, P02-W01..W05 implementation summary,
validation commands and results, database permission and unchanged-record
evidence, snapshot immutability and hash evidence, connection workspace
screenshots and role journey, Repomix coverage, gap register and Customer
Validation Queue updates, and explicit limitations.

P02 is submitted for owner review. No owner acceptance of P02 is claimed and no
P03 work is authorized or started.

## Latest sanitized Repomix

Generated from a clean `git archive` of application commit
`d6c5e2ef674584df9b7bcd71161ba09e271be9df` with `repomix@1.19.0`.

| Field | Value |
| --- | --- |
| File | [`repomix/repomix-output.xml`](repomix/repomix-output.xml) |
| SHA-256 | `85844499d3886de27713892a185a84db63481afe4d69ff5427717d8b2843df40` |
| Size | 734,913 bytes |
| Tracked files at tested commit | 225 |
| Files included | 96 |
| Included paths outside tested commit | 0 |
| Missing paths within selected coverage | 0 |
| Coverage manifest | [`repomix/REPOMIX_MANIFEST.csv`](repomix/REPOMIX_MANIFEST.csv) |
| Summary | [`repomix/REPOMIX_SUMMARY.json`](repomix/REPOMIX_SUMMARY.json) |
| Generation log | [`repomix/repomix-generation.log`](repomix/repomix-generation.log) |
| Manifest log | [`repomix/manifest-generation.log`](repomix/manifest-generation.log) |

Repomix security check flagged and excluded `.env.example` (placeholder-only
template, separately reviewable in Git). `backend/fixtures/p02/synthetic_accounts_p02.xlsx`
(binary synthetic fixture), `frontend/package-lock.json` and the binary guide
PDF are default/explicit exclusions verified separately by SHA-256 in
`docs/phase-evidence/P02/repomix/P02_REPOMIX_MANIFEST.csv`. Local `.env`,
`P001/`, `md_files/`, dependencies, build output and caches were never
committed.

## Evidence contents

| Path | Content |
| --- | --- |
| `docs/phase-evidence/P00/` | Accepted P00 baseline evidence and baseline screenshots |
| `docs/phase-evidence/P01/` | Retained P01 completion evidence, 10 screenshots, logs, validation and Repomix |
| `docs/phase-evidence/P02/P02_COMPLETION_REPORT.md` | P02 completion report |
| `docs/phase-evidence/P02/P02_DECISION_DISPOSITIONS_AND_PROVENANCE.md` | Approved baseline, documentation provenance and DEC-02/03/04/06/08/12 dispositions |
| `docs/phase-evidence/P02/validation/` | `P02_VALIDATION_RESULTS.csv` and `P02_CONNECTOR_VALIDATION.json` (27 checks, including real DB permission evidence) |
| `docs/phase-evidence/P02/ui/` | 6 P02 connection-workspace screenshots and walkthrough/API-UI parity JSON |
| `docs/phase-evidence/P02/logs/` | 108-test backend log, 33-test P00 log, frontend build log, connector/restart/DB permission log, UI log and Repomix logs |
| `docs/phase-evidence/P02/repomix/` | Repomix snapshot, coverage manifest, summary and source checksums at exact tested commit |
| `docs/phase-evidence/P02/source/instructions_sha256.txt` | Governing documentation version/file checksums under owner-approved provenance mechanism |
| `repomix/` | Latest sanitized Repomix, coverage manifest, summary and generation logs for exact tested commit `d6c5e2e` |
| `docs/gap-analysis/GAP_REGISTER.csv` | Canonical gap register with inherited P00/P01 rows plus P02 rows `GAP-P02-01..04` |
| `docs/Customer_Validation_Queue/` | Open P00, P01 and P02 owner questions (`CQ-P02-01..05` OPEN) |
| `docs/DATABASE_SETUP.md` | PostgreSQL setup, migrations 0001-0005, connector workspace endpoints and P02 configuration |
| `docs/REPO_LINKAGE.md` | Revision and evidence linkage record |
| `APPLICATION_COMMITS.md` | Application commit references and validation results |

## P02 validation status (developer-reproduced)

| Validation | Evidence | Result |
| --- | --- | --- |
| Full backend suite | `docs/phase-evidence/P02/logs/pytest-p02-full.log` | 108 passed, 1 inherited deprecation warning, exit 0 |
| Accepted P00 regression | `docs/phase-evidence/P02/logs/pytest-p00-regression.log` | 33 passed, exit 0 |
| Frontend production build | `docs/phase-evidence/P02/logs/frontend-build-p02.log` | `tsc && vite build` passed, exit 0 |
| Connector, restart and DB permission validation | `docs/phase-evidence/P02/validation/P02_CONNECTOR_VALIDATION.json` | 27/27 checks passed; 0001-0005 clean, repeat SKIPPED; 13 tables / 113 constraints / 13 triggers; real read-only role DML/DDL denied; source/destination rows unchanged |
| Browser walkthrough | `docs/phase-evidence/P02/ui/P02_UI_WALKTHROUGH.json` | 6 steps PASS, 6 screenshots, 0 JS console errors, API-UI parity assertions passed |
| V02-01 | Validation CSV and tests | PASS — capability registry and CSV/XLSX/PostgreSQL read adapters; unsupported capabilities fail closed |
| V02-02 | Validation CSV and tests | PASS with limitation — no credentials in API/logs/audit/Repomix; allowlist, metadata/private blocking and TLS policy enforced; live TLS handshake NOT_RUN (`GAP-P02-01`) |
| V02-03 | Validation CSV and tests | PASS — immutable versioned snapshots with provenance and hashes; changed input creates a new version |
| V02-04 | Validation CSV and tests | PASS — bounded ingestion, oversize/corrupt/encrypted/macro/formula/bomb rejection, cancellation leaves no snapshot |
| V02-05 | Validation JSON and tests | PASS — real read-only role and unchanged external records; revoked credentials fail safely |

## Screenshots and UI boundary

P02 connection-workspace screenshots are in `docs/phase-evidence/P02/ui/` and
cover analyst empty registry, CSV health/schema, snapshot v1 preview, snapshot
v2 history, redacted XLSX worksheet failure and reviewer read-only view. The
frontend is a navigation aid; the backend enforces every connector action.
Retained P01 screenshots are in `docs/phase-evidence/P01/ui/`.

## Open limitations

- Live TLS handshake against a TLS-enabled test endpoint is NOT_RUN
  (`GAP-P02-01`).
- In-request chunk-boundary cancellation only; durable worker and worker
  isolation remain deferred (`GAP-P02-02`, `GAP-P01-03`).
- XLSX/CSV cell values are kept as inert text; typed mapping is deferred
  (`GAP-P02-03`).
- Customer connectivity, data handling, residency, retention, recovery, TLS
  trust, limits and destination scope remain open in
  `docs/Customer_Validation_Queue/P02_Business_Questions.md`.
- Production identity and session management remain open (`CQ-P01-01`,
  `GAP-P01-02`); production/deployment is not authorized (DEC-12).
- Independent reviewer reproduction of tests, Repomix reconciliation and visual
  review remains outstanding; all submitted results are developer-reproduced.
