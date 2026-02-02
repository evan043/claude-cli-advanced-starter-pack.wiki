# Vision & Epic System

CCASP includes two powerful systems for managing complex development workflows: the GitHub Epic System and the Vision Driver Bot (VDB).

## GitHub Epic System

The Epic System enables multi-issue workflows with automatic progress tracking.

### Commands

| Command | Description |
|---------|-------------|
| `/create-github-epic` | Create epic with child issues |
| `/github-epic-menu` | Epic management dashboard |
| `/github-epic-status` | Progress tracking dashboard |

### Epic Hierarchy

```
Epic Issue (parent)
├── Child Issue #1 ─────┐
├── Child Issue #2 ─────┼── Linked via "Part of #epic"
├── Child Issue #3 ─────┤
└── Child Issue #N ─────┘

Progress synced to epic description automatically
```

### Creating an Epic

```bash
# In Claude Code CLI
/create-github-epic

# Follow prompts to:
# 1. Define epic title and description
# 2. Add child issues
# 3. Set priorities and labels
```

---

## Vision Driver Bot (VDB)

VDB is an autonomous development assistant that handles lint fixes, task execution, and progress tracking.

### VDB Commands

| Command | Description |
|---------|-------------|
| `ccasp vdb init` | Initialize VDB in project |
| `ccasp vdb status` | Show current status and queue |
| `ccasp vdb scan` | Scan boards for actionable items |
| `ccasp vdb execute` | Execute next task from queue |
| `ccasp vdb execute --dry-run` | Preview without running |
| `ccasp vdb queue` | Display task queue |
| `ccasp vdb stats [days]` | Show execution statistics |

### VDB Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                     VDB Workflow (Every 15 min)                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. SCAN                                                        │
│     └─ Check epics for ready phases                             │
│     └─ Identify stale tasks (>3 days)                          │
│     └─ Find unassigned work                                     │
│                                                                  │
│  2. QUEUE                                                        │
│     └─ Sort by priority (critical → high → normal)              │
│     └─ Limit to 5 items per scan                                │
│                                                                  │
│  3. EXECUTE                                                      │
│     └─ Pick highest priority item                               │
│     └─ Generate Claude prompt                                   │
│     └─ Run autonomous Claude Code session                       │
│     └─ Commit changes with VDB signature                        │
│                                                                  │
│  4. REPORT                                                       │
│     └─ Update epic phase status                                 │
│     └─ Post progress to GitHub issue                            │
│     └─ Log execution details                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### VDB Configuration

Create `.claude/vdb/config.json`:

```json
{
  "version": "1.0.0",
  "bot": {
    "name": "Vision Driver Bot",
    "emoji": "🤖",
    "commitAuthor": "Vision Driver Bot",
    "commitEmail": "vdb@users.noreply.github.com"
  },
  "boards": {
    "primary": "github",
    "github": {
      "enabled": true,
      "owner": "your-username",
      "repo": "your-repo"
    }
  },
  "watcher": {
    "pollInterval": "*/15 * * * *",
    "staleThresholdDays": 3
  }
}
```

### Setting Up GitHub Secrets

For GitHub Actions integration:

1. Go to **Settings → Secrets and variables → Actions**
2. Add these secrets:

| Secret | Value |
|--------|-------|
| `ANTHROPIC_API_KEY` | Your Claude API key |
| `VDB_PAT` | GitHub PAT with `repo` and `project` scopes |

### VDB Best Practices

1. **Start Small** - Test with a single epic first
2. **Monitor First Week** - Check logs frequently initially
3. **Set Clear Phases** - Well-defined phases execute better
4. **Use Labels** - Apply `vdb-managed` label to issues VDB should track
5. **Review Commits** - VDB commits include `🤖` for easy identification

---

**Next:** [PM Tools Integration](PM-Tools-Integration) | **Back to:** [Creating New Projects](Creating-New-Projects)
