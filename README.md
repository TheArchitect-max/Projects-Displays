# THEARCHITECT_MAX — Projects-Displays

Static publication library mirroring the canonical [MyProjects portfolio](https://thearchitect-max.github.io/MyProjects/displays/).

## Approved source and scope

- Canonical hub commit: `cd0b5109e835c6e9473906e4c0a8fdce57a4db39` (merged and verified on main).
- Dated portfolio review: 9 December 2026; 141 private project identities, TA-IP-001–142 excluding retired TA-IP-128. All source-side identities were confirmed in the hub review.
- Individual seller asking references total EUR 26,202,500; reproduction estimates EUR 109,954,500. These are seller assumptions, not independent market value, expenditure or revenue.
- The display snapshot comprises 485 public files, including 141 product presentations, briefs and factsheets and historical compatibility routes. Verification is required at the exact candidate head.
- [Development & investment strategy](https://thearchitect-max.github.io/MyProjects/strategy.html) distinguishes independent R&D, asset selection and selective commercialization.

MyProjects is the sole canonical public publication. This repository never overwrites it. No private implementation, credentials, application runtime, account, session, database or payment processing is hosted here.

## Maintenance and acceptance

See [maintenance contract](MAINTENANCE_CONTRACT.md). On a pinned checkout of the hub, use `python3 tools/sync_snapshot.py /path/to/MyProjects` (read-only by default), `node tools/build_calculation_check.cjs` and `python3 tools/validate.py /path/to/MyProjects`. For intentional regeneration only, `--write` copies the complete approved public file set on a candidate branch. CI validates; it is not an application server.

The publication is date-scoped: source-reported evidence is not fresh private product execution, certification, rights clearance or proof of market demand. New source changes require project-specific review before changing product claims or price.
