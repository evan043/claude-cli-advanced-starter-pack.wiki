# Ralph Loop Testing

The `/ralph` command implements a continuous test-fix cycle that runs until all tests pass.

## Quick Start

```bash
# Run Ralph loop with default test command
/ralph

# Run with specific test command
/ralph pytest tests/

# Run with max iterations
/ralph --max-iterations 10
```

## How Ralph Works

```
┌─────────────────────────────────────────────────────────────────┐
│                     Ralph Loop Workflow                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                    ┌──────────────────┐                         │
│                    │   START RALPH    │                         │
│                    └────────┬─────────┘                         │
│                             │                                    │
│                             ▼                                    │
│           ┌─────────────────────────────────────┐               │
│           │         RUN TEST SUITE              │               │
│           │    (npm test / pytest / etc)        │               │
│           └─────────────────┬───────────────────┘               │
│                             │                                    │
│                    ┌────────┴────────┐                          │
│                    │  ALL PASSING?   │                          │
│                    └────────┬────────┘                          │
│                    YES │         │ NO                            │
│                        │         │                               │
│           ┌────────────┘         └────────────┐                 │
│           │                                   │                  │
│           ▼                                   ▼                  │
│  ┌────────────────┐               ┌───────────────────┐         │
│  │   SUCCESS!     │               │  ANALYZE FAILURES │         │
│  │   Exit Loop    │               │  ├─ Parse errors  │         │
│  └────────────────┘               │  ├─ Identify files│         │
│                                   │  └─ Extract line #│         │
│                                   └─────────┬─────────┘         │
│                                             │                    │
│                                             ▼                    │
│                                   ┌───────────────────┐         │
│                                   │    APPLY FIXES    │         │
│                                   │  ├─ Edit files    │         │
│                                   │  ├─ Add imports   │         │
│                                   │  └─ Fix logic     │         │
│                                   └─────────┬─────────┘         │
│                                             │                    │
│                           ┌─────────────────┴────────────┐      │
│                           │   MAX ITERATIONS REACHED?    │      │
│                           └─────────────────┬────────────┘      │
│                                    NO │         │ YES           │
│                                       │         │                │
│                             ┌─────────┘         └───────┐       │
│                             │                           │        │
│                             │ (loop back)       ┌────────────┐  │
│                             │                   │ PARTIAL    │  │
│                             │                   │ SUCCESS    │  │
│                             │                   │ Report     │  │
│                             │                   └────────────┘  │
│                             └────────────────────────────────────┘
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Ralph Output Format

Ralph produces structured JSON output for tracking:

```json
{
  "session_id": "ralph-2026-02-01-143022",
  "start_time": "2026-02-01T14:30:22Z",
  "end_time": "2026-02-01T14:45:18Z",
  "iterations": 4,
  "max_iterations": 10,
  "final_status": "success",
  "test_command": "npm test",
  "failures_fixed": [
    {
      "iteration": 1,
      "file": "src/utils/parser.js",
      "line": 42,
      "error": "TypeError: Cannot read property 'map' of undefined",
      "fix": "Added null check before array.map()"
    }
  ]
}
```

## Configuration

Configure Ralph in `.claude/config.json`:

```json
{
  "ralph": {
    "default_command": "npm test",
    "max_iterations": 10,
    "timeout_per_iteration": 120000,
    "stop_on_lint_error": false,
    "auto_commit_fixes": false
  }
}
```

## Use Cases

1. **After Large Refactoring** - Fix cascading test failures
2. **Dependency Updates** - Resolve breaking changes
3. **Type System Migration** - Fix type errors iteratively
4. **CI Pipeline Recovery** - Fix locally before push

---

**Next:** [Phased Development](Phased-Development) | **Back to:** [Full-Stack Deployment](Full-Stack-Deployment)
