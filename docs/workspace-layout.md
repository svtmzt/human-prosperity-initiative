# HPI local workspace layout

This document describes the **Cursor / filesystem workspace** that wraps the public Git repository. It is not a substitute for [GOVERNANCE.md](../GOVERNANCE.md) or the founding charter.

## Layout

| Path | Role | In Git? |
|------|------|---------|
| `Repository/` (this repo) | Canonical [HPI website and research repo](https://github.com/svtmzt/human-prosperity-initiative); **open this folder** or root [`HPI.code-workspace`](../HPI.code-workspace) for daily work | Yes |
| `Operations/` | Private inventories, acceptance logs, Drive snapshots | No (local only) |
| `Operations/archive/quality-assurance-con01/` | Frozen HPI-CON-01 QA evidence (63 files) | No |
| `Quality Assurance` (symlink) | Points to the archive path above for legacy documented URLs | No |
| Parent `README.md`, `PROJECT-INDEX.md`, `CONSOLIDATION-REPORT.md` | Local index only when using the wide workspace folder | No |

## Working copies

- **Build output:** `Repository/dist/` and `Repository/qa-artifacts/` are git-ignored. Scripts write QA artifacts under `qa-artifacts/` only; long-term evidence belongs in `Operations/` (or `Operations/archive/`) with a manifest, not in Git.
- **CON-01 browser report:** canonical copy `../Operations/final-browser-report.json` (SHA documented in parent `PROJECT-INDEX.md`).
- **Private science/runtime:** `~/Library/Application Support/HPI/` — never commit or publish.

## Verification

From `Repository/`:

```bash
git fetch origin main && git status --short --branch
HPI_COMMIT_SHA="$(git rev-parse HEAD)" npm run check
```

Recovery refs, QA run table, and Google Drive snapshot checksums are recorded in the parent workspace file `PROJECT-INDEX.md` (local only; not published on the public site).