# HPI local workspace layout

This document describes the **Cursor / filesystem workspace** that wraps the public Git repository. It is not a substitute for [GOVERNANCE.md](../GOVERNANCE.md) or the founding charter.

## Layout

| Path | Role | In Git? |
|------|------|---------|
| `Repository/` | Canonical [HPI website and research repo](https://github.com/svtmzt/human-prosperity-initiative); `main` is the integration branch | Yes |
| `Operations/` | Private consolidation inventories, acceptance logs, checksums, non-canonical Drive snapshots | No (local only) |
| `Quality Assurance/` | Byte-preserved historical QA and AI evaluation runs (HPI-CON-01) | No |
| `README.md`, `PROJECT-INDEX.md`, `CONSOLIDATION-REPORT.md` | Workspace index and CON acceptance at parent level | No |

## Working copies

- **Build output:** `Repository/dist/` and `Repository/qa-artifacts/` are git-ignored. Scripts write QA artifacts under `qa-artifacts/`; do not treat them as long-term evidence unless copied to `Operations/` or `Quality Assurance/` with a recorded run ID.
- **CON-01 browser report:** canonical copy `../Operations/final-browser-report.json` (SHA documented in parent `PROJECT-INDEX.md`).
- **Private science/runtime:** `~/Library/Application Support/HPI/` — never commit or publish.

## Verification

From `Repository/`:

```bash
git fetch origin main && git status --short --branch
HPI_COMMIT_SHA="$(git rev-parse HEAD)" npm run check
```

Recovery refs, QA run table, and Google Drive snapshot checksums are recorded in the parent workspace file `PROJECT-INDEX.md` (local only; not published on the public site).