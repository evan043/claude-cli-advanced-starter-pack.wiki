# PR Merge Workflow

The `/pr-merge` command provides a comprehensive 9-phase merge process with blocker detection, worktree testing, and contributor messaging.

## Quick Start

```bash
# In Claude Code CLI
/pr-merge 123

# Or without PR number (prompts for selection)
/pr-merge
```

## The 9-Phase Process

```
┌─────────────────────────────────────────────────────────────────┐
│                   PR Merge Workflow Phases                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PHASE 1: PR Validation                                          │
│  ├─ Fetch PR details via `gh pr view`                           │
│  ├─ Check PR state (open, merged, closed)                       │
│  └─ Extract title, author, base branch                          │
│                                                                  │
│  PHASE 2: Blocker Detection                                      │
│  ├─ Check CI status (`gh pr checks`)                            │
│  ├─ Count pending/failing checks                                │
│  ├─ Check review requirements                                   │
│  └─ Identify merge conflicts                                    │
│                                                                  │
│  PHASE 3: Blocker Resolution (if needed)                        │
│  ├─ Prompt for each blocker type                                │
│  ├─ Options: Wait, Skip, Cancel, Admin override                 │
│  └─ Log decisions for audit trail                               │
│                                                                  │
│  PHASE 4: Worktree Testing                                       │
│  ├─ Create isolated worktree                                    │
│  ├─ Fetch PR branch                                             │
│  ├─ Run test suite in worktree                                  │
│  └─ Clean up worktree                                           │
│                                                                  │
│  PHASE 5: Pre-Merge Confirmation                                 │
│  ├─ Display summary of changes                                  │
│  ├─ Show test results                                           │
│  └─ Request final confirmation                                  │
│                                                                  │
│  PHASE 6: Merge Execution                                        │
│  ├─ Determine merge method (squash/merge/rebase)               │
│  ├─ Execute `gh pr merge`                                       │
│  └─ Handle merge failures                                       │
│                                                                  │
│  PHASE 7: Branch Cleanup                                         │
│  ├─ Delete remote branch (if configured)                        │
│  ├─ Delete local branch                                         │
│  └─ Update local refs                                           │
│                                                                  │
│  PHASE 8: Post-Merge Actions                                     │
│  ├─ Trigger deployment (if configured)                          │
│  ├─ Update project board status                                 │
│  └─ Close related issues                                        │
│                                                                  │
│  PHASE 9: Contributor Notification                               │
│  ├─ Post thank-you comment to PR                                │
│  ├─ Tag contributor in issue updates                            │
│  └─ Generate merge summary                                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Blocker Types and Resolutions

| Blocker | Auto-Detected | Resolution Options |
|---------|---------------|-------------------|
| Failing CI | Yes | Wait, Retry, Skip, Admin |
| Pending Reviews | Yes | Request review, Skip |
| Merge Conflicts | Yes | Resolve locally, Cancel |
| Draft PR | Yes | Mark ready, Cancel |
| Branch Protection | Yes | Admin bypass, Cancel |

## Merge Methods

```bash
# Squash merge (default) - combines all commits
gh pr merge 123 --squash

# Regular merge - preserves commit history
gh pr merge 123 --merge

# Rebase - linear history
gh pr merge 123 --rebase
```

## Admin Override

For urgent merges with passing local tests but failing CI:

```bash
# Use --admin flag to bypass checks
gh pr merge 123 --admin --squash
```

## Configuration

Configure merge behavior in `.claude/config.json`:

```json
{
  "pr_merge": {
    "default_method": "squash",
    "delete_branch_after_merge": true,
    "run_worktree_tests": true,
    "test_command": "npm test",
    "notify_contributors": true,
    "auto_close_issues": true
  }
}
```

---

**Next:** [Full-Stack Deployment](Full-Stack-Deployment) | **Back to:** [CI/CD Pipelines](CICD-Pipelines)
