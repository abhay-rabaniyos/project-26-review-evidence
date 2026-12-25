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
| P01-W02..W04 tested source | `9948fb2f41713a500e2f1a8ff59b17b18d70be67` | Grants, approvals, lifecycle, audit and advisory workspace |

## Direct links

- P01-W01 tested source:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/commit/2ba9cbb4f8363f8ad383df2405bcb662642904dd
- P01-W02..W04 tested source:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/commit/9948fb2f41713a500e2f1a8ff59b17b18d70be67
- P01 comparison from starting revision to latest tested source:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/compare/309b67f6dfa6f4ff5d802d1cf3a514e60c0602ea...9948fb2f41713a500e2f1a8ff59b17b18d70be67
- P01-W01 comparison:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/compare/309b67f6dfa6f4ff5d802d1cf3a514e60c0602ea...2ba9cbb4f8363f8ad383df2405bcb662642904dd

## Test execution at exact tested commits

- `2ba9cbb4f8363f8ad383df2405bcb662642904dd`: full backend suite re-run on
  a clean archive with real PostgreSQL 16.16; 63 passed, exit 0.
- `9948fb2f41713a500e2f1a8ff59b17b18d70be67`: full backend suite with real
  PostgreSQL 16.16; 81 passed, exit 0. Migration 0001 and 0002 apply cleanly and
  skip on repeat. P00 regression tests pass unchanged.

## Current application main head

- Current `main`: `d7bfbf3d014380ae144d3e2b7cec5e76a25d452b` (docs-only gap
  register update after the tested W02-W04 source commit)
- Tested W02-W04 source remains: `9948fb2f41713a500e2f1a8ff59b17b18d70be67`
- Gap update link:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/commit/d7bfbf3d014380ae144d3e2b7cec5e76a25d452b

## Current application main head

- Current `main`: `d7bfbf3d014380ae144d3e2b7cec5e76a25d452b` (docs-only gap
  register update after the tested W02-W04 source commit)
- Tested W02-W04 source remains: `9948fb2f41713a500e2f1a8ff59b17b18d70be67`
- Gap update link:
  https://github.com/abhay-rabaniyos/project-26-crm-migration/commit/d7bfbf3d014380ae144d3e2b7cec5e76a25d452b
