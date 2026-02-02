# npm Updates & Backup System

CCASP includes a sophisticated update system that protects customizations while enabling new features.

## Update Modes Overview

CCASP offers two update modes with different behaviors:

| Mode | Command | Behavior |
|------|---------|----------|
| **Smart Update** | `/update-smart` | Protects customizations, merges new features |
| **Full Update** | `ccasp init --force` | Overwrites all assets, preserves config only |

## Smart Update System

The Smart Update system intelligently handles updates:

```
┌─────────────────────────────────────────────────────────────────┐
│                   Smart Update Workflow                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  /update-smart or /update-check                                  │
│           │                                                      │
│           ▼                                                      │
│  ┌─────────────────────────────────────────┐                    │
│  │   Check npm registry for new version    │                    │
│  └─────────────────────────────────────────┘                    │
│           │                                                      │
│           ▼                                                      │
│  ┌─────────────────────────────────────────┐                    │
│  │     Compare installed vs latest          │                    │
│  └─────────────────────────────────────────┘                    │
│           │                                                      │
│     ┌─────┴─────┐                                               │
│     │           │                                                │
│ Up to date   Update available                                    │
│     │           │                                                │
│     ▼           ▼                                                │
│ "All good!"  Show highlights + change significance              │
│                 │                                                │
│         ┌───────┴───────┐                                       │
│         │               │                                        │
│     Smart (A)       Full (B)                                     │
│         │               │                                        │
│         ▼               ▼                                        │
│   Merge changes    Overwrite all                                 │
│   Keep customs     Fresh install                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Change Significance Levels

The smart merge system analyzes changes into three levels:

| Level | Trigger | Action |
|-------|---------|--------|
| **High** | Structural changes (headers, exports) or >50% changed | Requires user review |
| **Medium** | Configuration changes or 20-50% changed | Show diff, offer merge options |
| **Low** | Comments-only or <20% changed | Auto-merge allowed |

## Customization Tracking

CCASP tracks which assets you've customized:

**State File**: `.claude/config/usage-tracking.json`

```json
{
  "assets": {
    "commands/menu.md": {
      "firstUsed": "2026-01-15T10:00:00Z",
      "lastUsed": "2026-02-01T14:30:00Z",
      "useCount": 47,
      "customized": true
    }
  }
}
```

When you modify a file from its template version, it's marked as `customized: true`. Smart update will protect these files.

## Update Notification Settings

**State File**: `.claude/config/ccasp-state.json`

| Setting | Value | Purpose |
|---------|-------|---------|
| Cache Duration | 1 hour | Prevents constant npm registry checks |
| Reminder Interval | 7 days | Time between update reminders |
| Dismissal Tracking | Unlimited | Suppress specific version notifications |

## Backup System

Before major updates, CCASP creates automatic backups:

**Backup Location**: `~/.claude/ccasp-project-backups/`

```
~/.claude/ccasp-project-backups/
├── my-project_2026-02-01T10-30-00/
│   ├── .claude/
│   │   ├── commands/
│   │   ├── hooks/
│   │   └── config/
│   ├── CLAUDE.md
│   └── manifest.json
└── my-project_2026-01-28T14-15-00/
    └── ...
```

**Backup Features:**
- **Full backup** of `.claude/` folder and `CLAUDE.md`
- **Manifest tracking** with timestamps and file counts
- **Rotation**: Keep last 5 backups per project (oldest purged)
- **Exclusions**: Skips `node_modules`, `.git`

## Auto-Repair Feature

During `ccasp init`, outdated hooks are detected and repaired:

```
[REPAIR] Found outdated hooks:
  • ccasp-update-check.js (v1.8.25 → v2.2.3)
  • happy-mode-detector.js (v1.8.24 → v2.2.3)

Auto-repairing... Done!
```

## Restoring from Backup

To restore a previous version:

```bash
# List available backups
ls ~/.claude/ccasp-project-backups/

# Restore specific backup (manual process)
cp -r ~/.claude/ccasp-project-backups/my-project_2026-02-01T10-30-00/.claude ./

# Or selectively restore a file
cp ~/.claude/ccasp-project-backups/my-project_2026-02-01T10-30-00/.claude/commands/menu.md ./.claude/commands/
```

## Best Practices

1. **Review changelogs** before updating to understand what's new
2. **Use Smart mode first** to protect customizations
3. **Backup critical customizations** manually if unsure
4. **Test after update** by running key commands
5. **Check hook versions** with `ccasp status` after update

---

**Back to:** [Contributing](Contributing) | **Home:** [Home](Home)
