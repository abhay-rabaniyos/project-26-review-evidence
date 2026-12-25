# Application commit references

Application source repository:
https://github.com/abhay-rabaniyos/project-26-crm-migration

Branch: `main` (public, full existing Git history preserved).

| Stage | Commit SHA | Purpose |
| --- | --- | --- |
| Accepted AA008 baseline | `6a70681e9390c8b7a0c9784db7b9ed798716dcb5` | Accepted P00 source baseline |
| P00 evidence adoption | `13e40ccf1b2121b32e83c62600ee4862b0133051` | Record P00 baseline adoption and characterization evidence |
| P01 starting revision | `309b67f6dfa6f4ff5d802d1cf3a514e60c0602ea` | Main before P01-W01 edits |
| P01-W01 tested source | `2ba9cbb4f8363f8ad383df2405bcb662642904dd` | Tenant, membership and scoped project foundation |
| P01-W01 evidence record | `1a78058aa56a5a0986967c8c6e76a619fb2cb076` | Commit and push evidence |
| P01-W01 reconciliation | `8aef23eab4752d1199a297007191b1e6e9bbaef7` | Tested commit and Repomix reconciliation |
| P01-W02..W04 backend tested source | `9948fb2f41713a500e2f1a8ff59b17b18d70be67` | Grants, approvals, lifecycle, audit and advisory backend workspace |
| P01 gap register update (previous main) | `d7bfbf3d014380ae144d3e2b7cec5e76a25d452b` | Docs-only gap register refresh |
| **P01 completion tested source** | `4b86535edd1ab49f658f64d6d65ba7332925d967` | Migration 0003, authorization invariants, lifecycle concurrency, full P00 scenario reconciliation and role-first frontend workspace |
| **P01 completion evidence-only update** | `1209a0f68943fb4a486b9e237274ab8924e17d7a` | Final completion report, evidence, gap/CQ updates and fresh Repomix coverage; no runtime change after tested commit |

## Direct links

- P01 completion tested source:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/commit/4b86535edd1ab49f658f64d6d65ba7332925d967
- P01 completion docs/evidence-only update:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/commit/1209a0f68943fb4a486b9e237274ab8924e17d7a
- Comparison from P01 starting revision to final tested source:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/compare/309b67f6dfa6f4ff5d802d1cf3a514e60c0602ea...4b86535edd1ab49f658f64d6d65ba7332925d967
- Comparison from previous backend tested source to final tested source:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/compare/9948fb2f41713a500e2f1a8ff59b17b18d70be67...4b86535edd1ab49f658f64d6d65ba7332925d967

## Test execution at exact tested commits

- `2ba9cbb4f8363f8ad383df2405bcb662642904dd`: full backend suite on clean
  archive with real PostgreSQL 16.16; 63 passed, exit 0.
- `9948fb2f41713a500e2f1a8ff59b17b18d70be67`: full backend suite with real
  PostgreSQL 16.16; 81 passed, exit 0.
- `4b86535edd1ab49f658f64d6d65ba7332925d967`: full backend suite with real
  PostgreSQL 16.16; 95 passed, 1 nonblocking deprecation warning, exit 0.
  P00 regression files: 33 passed, exit 0. Frontend production build:
  `tsc && vite build` passed. Clean migration 0001-0003 and repeat skip passed.
  Actual Uvicorn stop/start against isolated PostgreSQL database passed all
  retention checks. Browser role walkthrough: 9 steps, 10 screenshots, 0 JS
  console errors. P00 baseline: 3 seeds + 6 fixtures = 9/9 reconciled.

## Current application main head

- Current `main`: `1209a0f68943fb4a486b9e237274ab8924e17d7a` (docs/evidence-only
  completion update after the exact tested implementation commit)
- Exact tested implementation commit remains:
  `4b86535edd1ab49f658f64d6d65ba7332925d967`
- Docs/evidence-only update:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/commit/1209a0f68943fb4a486b9e237274ab8924e17d7a
