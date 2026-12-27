# Application commits and evidence references

## P03 — Schema discovery and profiling

- Approved P03 starting revision:
  `65f27c05f6998beaafeeaddf7993f632622d9e7c`
- Exact P03 tested implementation commit:
  `89c4aecbb0934858039fb1c82a218e681d59d458`
- Evidence/docs commit on application `main`:
  `19a937e2b994c489159e12dd30bcdacbdbf42081`
- Source comparison:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/compare/65f27c05f6998beaafeeaddf7993f632622d9e7c...89c4aecbb0934858039fb1c82a218e681d59d458
- Full backend suite at tested commit: 115 passed, 1 inherited deprecation
  warning, exit 0 (`docs/phase-evidence/P03/logs/pytest-p03-full.log`).
- P00 regression: 33 passed, exit 0
  (`docs/phase-evidence/P03/logs/pytest-p00-regression.log`).
- Frontend production build: `tsc && vite build` passed, exit 0
  (`docs/phase-evidence/P03/logs/frontend-build-p03.log`).
- Clean migration 0001-0006 then repeat SKIPPED; schema 19 tables / 171
  constraints / 23 triggers (`docs/phase-evidence/P03/validation/P03_DISCOVERY_VALIDATION.json`).
- Discovery validation: 19/19 checks passed, including RF-P02-03 closure:
  6-row dataset with preview 2 fully readable beyond preview, source change
  created snapshot v2 without replacing v1, tenant isolation 404, API restart
  retained rows (`snapshot_rows=6`, `snapshot_row_staging=0`) and profiles.
- Role-controlled masking: default masked preview; explicit unmask only for
  ANALYST on active project, audited; non-analyst 403
  `MASKED_VALUE_ACCESS_DENIED`; no raw sensitive values in profiles, audit,
  errors or logs; no raw export route.
- Browser discovery workspace walkthrough: 5 steps, 5 screenshots, 0 JS
  console errors, analyst and reviewer role journeys with API-UI parity.
- P03 Repomix: 109 included of 253 tracked files, 951,630 bytes, SHA-256
  `918643fa1512bc5dfcf2367d24aa4e680c5d132a170d3b123d947b2defe60830`.
- P03 evidence repository commit: recorded in the P03 completion comment after
  push and verified against the remote.

## P02 — Connector contracts and safe snapshot acquisition

- Approved P02 starting revision:
  `baed47914d3949c967bd693f8dd0393105b83cc9`
- Exact P02 tested implementation commit:
  `d6c5e2ef674584df9b7bcd71161ba09e271be9df`
- Source comparison:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/compare/baed47914d3949c967bd693f8dd0393105b83cc9...d6c5e2ef674584df9b7bcd71161ba09e271be9df
- Full backend suite at tested commit: 108 passed, 1 inherited deprecation
  warning, exit 0 (`docs/phase-evidence/P02/logs/pytest-p02-full.log`).
- P00 regression: 33 passed, exit 0
  (`docs/phase-evidence/P02/logs/pytest-p00-regression.log`).
- Frontend production build: `tsc && vite build` passed, exit 0
  (`docs/phase-evidence/P02/logs/frontend-build-p02.log`).
- Clean migration 0001-0005 then repeat SKIPPED; schema 13 tables / 113
  constraints / 13 triggers (`docs/phase-evidence/P02/validation/P02_CONNECTOR_VALIDATION.json`).
- Actual Uvicorn stop/start retained snapshots, versions, audit and connection
  state; re-read created snapshot version 2 without replacing version 1.
- Real PostgreSQL read-only role: source insert/update/delete/create/drop and
  destination insert/update/delete denied with `InsufficientPrivilege`; source
  and destination rows unchanged; revoked credentials produced sanitized
  `CONNECTOR_AUTH_FAILED` and `CONNECTOR_PERMISSION_DENIED`.
- Browser connection workspace walkthrough: 6 steps, 6 screenshots, 0 JS
  console errors, analyst and reviewer role journeys with API-UI parity.
- P02 Repomix: 96 included of 225 tracked files, 734,913 bytes, SHA-256
  `85844499d3886de27713892a185a84db63481afe4d69ff5427717d8b2843df40`.
- P02 evidence repository commit: recorded in the P02 completion comment after
  push and verified against the remote.

## P01 — Enterprise foundation and scoped projects

- Previous tested implementation: `4b86535edd1ab49f658f64d6d65ba7332925d967`
  — 95 passed; migrations 0001-0003; 9-step walkthrough with 10 screenshots.
- Final P01 tested implementation: `0cb1818f4f9776ee24d38a1d30ff340d926ab9e4`
  — adds migration 0004 and explicit draft submission-for-review lifecycle;
  97 passed, 1 warning, exit 0; P00 regression 33 passed; frontend build
  passed; clean 0001-0004 then skipped, 10 tables / 77 constraints / 8 triggers;
  restart validation and 9-step browser walkthrough passed (10 screenshots).
- P01 evidence repository revision: `a55d5d0686e90d8376d347d61b1859ce67f66ee4`.
- Owner accepted P01 with documented limitations and authorized P02 in the
  current P02 discussion.

## Earlier tested commits

- `2ba9cbb4f8363f8ad383df2405bcb662642904dd`: P01-W01 backend; 63 passed, exit 0.
- `9948fb2f41713a500e2f1a8ff59b17b18d70be67`: backend-only P01-W02..W04;
  81 passed, exit 0.
- `4b86535edd1ab49f658f64d6d65ba7332925d967`: consolidated P01 including
  workspace UI; 95 passed, exit 0; 33 P00 regression passed; 9-step UI
  walkthrough, 10 screenshots, 0 JS console errors; 9/9 P00 scenario
  reconciliation.
