# Refactoring Workflow

The `/refactor-workflow` command provides a structured 8-step refactoring process with safety checkpoints.

## Quick Start

```bash
# Start guided refactoring
/refactor-workflow src/components/UserProfile.jsx

# Pre-refactoring safety check
/refactor-prep src/components/UserProfile.jsx

# Quick quality gate
/refactor-check
```

## The 8-Step Process

```
┌─────────────────────────────────────────────────────────────────┐
│                 Refactoring Workflow Steps                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  STEP 1: Safety Check (/refactor-prep)                          │
│  ├─ Verify clean git state                                      │
│  ├─ Check test coverage exists                                  │
│  ├─ Ensure CI is passing                                        │
│  └─ Create backup branch                                        │
│                                                                  │
│  STEP 2: Create Feature Branch                                   │
│  ├─ git checkout -b refactor/component-name                     │
│  └─ Create GitHub issue for tracking                            │
│                                                                  │
│  STEP 3: Capture Golden Master                                   │
│  ├─ /golden-master capture target-file                          │
│  └─ Store behavior snapshots                                    │
│                                                                  │
│  STEP 4: Analyze Complexity (/refactor-analyze)                  │
│  ├─ Calculate cyclomatic complexity                             │
│  ├─ Identify code smells                                        │
│  ├─ Generate task list                                          │
│  └─ Prioritize refactoring targets                              │
│                                                                  │
│  STEP 5: Execute Refactoring                                     │
│  ├─ Apply changes incrementally                                 │
│  ├─ Commit after each logical change                            │
│  └─ Run tests after each commit                                 │
│                                                                  │
│  STEP 6: Verify Golden Master                                    │
│  ├─ /golden-master verify target-file                           │
│  └─ Confirm behavior unchanged                                  │
│                                                                  │
│  STEP 7: Quality Gate (/refactor-check)                          │
│  ├─ Run linting                                                 │
│  ├─ Run type checking                                           │
│  ├─ Run affected tests                                          │
│  └─ Verify coverage maintained                                  │
│                                                                  │
│  STEP 8: Create PR                                               │
│  ├─ Push branch to remote                                       │
│  ├─ Create PR with refactoring notes                            │
│  └─ Request code review                                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Related Commands

| Command | Purpose |
|---------|---------|
| `/refactor-prep` | Pre-refactoring safety checklist |
| `/refactor-analyze` | Deep complexity analysis |
| `/refactor-check` | Fast quality gate (lint, type, test) |
| `/refactor-cleanup` | Daily maintenance (fix lint, remove unused) |
| `/golden-master` | Behavior snapshot capture/verify |

## Configuration

Configure refactoring preferences in `.claude/config.json`:

```json
{
  "refactoring": {
    "create_backup_branch": true,
    "create_github_issue": true,
    "require_golden_master": false,
    "min_coverage_threshold": 80,
    "lint_command": "npm run lint",
    "test_command": "npm test",
    "typecheck_command": "npm run typecheck"
  }
}
```

## Best Practices

1. **Never refactor on main/master** - Always use a feature branch
2. **Commit frequently** - Small, atomic commits are easier to review
3. **Run tests continuously** - Catch regressions immediately
4. **Document changes** - Explain why, not just what
5. **Get code review** - Fresh eyes catch issues you miss

---

**Next:** [Forking & Development](Forking-Development) | **Back to:** [Golden Master Testing](Golden-Master-Testing)
