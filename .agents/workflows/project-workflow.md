---
description: Architecture Overview
---

# AI Chronicle — Architecture Overview

AI Chronicle supports **two detection strategies** that are auto-selected based on the project environment.
This ensures both experienced developers (with git) and newbies (without git) are supported.

---

## Detection Flow

```
ai-chronicle scan
       │
       ▼
┌─────────────────┐
│  Auto Detector  │  ← checks for .git/ directory
└────────┬────────┘
         │
    ┌────┴─────────────────────┐
    │                          │
    ▼ Has .git/                ▼ No .git/ (newbie)
┌───────────────┐     ┌────────────────────┐
│  Git Detector │     │ Artifact Detector  │
│               │     │                    │
│  git log      │     │  .cursor/          │
│  git diff     │     │  .cline/tasks/     │
│               │     │  copilot logs      │
└──────┬────────┘     └─────────┬──────────┘
       └──────────┬─────────────┘
                  ▼
         ┌────────────────┐
         │  model.Commit  │  ← unified data model
         └────────┬───────┘
                  ▼
         ┌────────────────┐
         │   SQLite DB    │  ← local storage
         └────────┬───────┘
         ┌────────┴────────┐
         ▼                 ▼
   ┌──────────┐     ┌──────────────┐
   │  stats/  │     │   export/    │
   │calculator│     │ csv,json,tbl │
   └──────────┘     └──────────────┘
         │                 │
         └────────┬────────┘
                  ▼
           ┌──────────┐
           │   CLI    │  ← scan | stats | export
           └──────────┘
```

---

## Package Responsibilities

| Package | Role |
|---|---|
| `internal/model/` | Shared domain types: `Commit`, `Attribution`, `AgentType` |
| `internal/detector/` | Strategy pattern — auto-selects git or artifact mode |
| `internal/git/` | Runs `git log` + `git diff`, parses commit messages |
| `internal/watcher/` | Scans agent artifact files (Cursor, Cline, Copilot) |
| `internal/db/` | SQLite init, schema, CRUD repositories |
| `internal/stats/` | Calculates % attribution per agent/model |
| `internal/export/` | Formatters: CSV, JSON, Table |
| `internal/cli/` | Cobra commands: `scan`, `stats`, `export` |

---

## Agent Detection Patterns

### Git Mode (commit message markers)
| Agent | Marker Pattern |
|---|---|
| Cursor | `"Cursor AI"` in commit message |
| Cline | `"Cline:"` prefix |
| Copilot | GitHub Copilot markers |
| Manual | No marker (unmarked commit) |

### Artifact Mode (file-based)
| Agent | Artifact Path |
|---|---|
| Cursor | `.cursor/` — chat history, composer sessions |
| Cline | `.cline/tasks/` — task metadata, file diffs |
| Copilot | `.github/copilot/`, VS Code extension logs |

---

## CLI Command Reference

```bash
# Auto-detect mode (git if available, artifact fallback)
ai-chronicle scan

# Force a specific mode
ai-chronicle scan --mode=git
ai-chronicle scan --mode=artifact

# Real-time watching (artifact mode only)
ai-chronicle scan --mode=artifact --watch

# View stats
ai-chronicle stats --format=table

# Export report
ai-chronicle export --format=csv --output=report.csv
ai-chronicle export --format=json --output=report.json
```

---

## Data Flow (Detailed)

```
1. SCAN
   CLI scan command
     → Auto Detector (checks .git/)
     → Git Detector OR Artifact Detector
     → Produces []model.Commit
     → Saved to SQLite (db/)

2. STATS
   CLI stats command
     → Reads from SQLite
     → stats/calculator.go
     → Produces []model.Attribution
     → Renders as table

3. EXPORT
   CLI export command
     → Reads from SQLite
     → export/csv.go OR export/json.go
     → Writes to file
```