# Golden Master Testing

The `/golden-master` command generates characterization tests before refactoring to capture current behavior.

## What is Golden Master Testing?

Golden Master (also called "characterization testing") captures the current output of code before refactoring, then verifies the refactored code produces identical output.

## Quick Start

```bash
# Capture current behavior
/golden-master capture src/utils/parser.js

# After refactoring, verify behavior unchanged
/golden-master verify src/utils/parser.js
```

## Golden Master Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                 Golden Master Testing Flow                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CAPTURE PHASE (Before Refactoring)                              │
│  ├─ Run /golden-master capture                                  │
│  ├─ Execute target functions with test inputs                   │
│  ├─ Record all outputs to snapshot files                        │
│  └─ Store in .claude/golden-master/                             │
│                                                                  │
│  REFACTORING PHASE                                               │
│  ├─ Make code changes                                           │
│  ├─ Improve structure, readability, performance                 │
│  └─ Golden master snapshots remain unchanged                    │
│                                                                  │
│  VERIFY PHASE (After Refactoring)                                │
│  ├─ Run /golden-master verify                                   │
│  ├─ Execute same functions with same inputs                     │
│  ├─ Compare outputs to snapshots                                │
│  └─ Report any differences                                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Snapshot Format

Golden master snapshots are stored as JSON:

```json
{
  "function": "parseConfig",
  "file": "src/utils/parser.js",
  "captured_at": "2026-02-01T12:00:00Z",
  "test_cases": [
    {
      "input": {"key": "value"},
      "output": {"parsed": true, "data": {"key": "value"}},
      "error": null
    },
    {
      "input": null,
      "output": null,
      "error": "ConfigError: Input cannot be null"
    }
  ]
}
```

## Use Cases

1. **Legacy Code Refactoring** - No existing tests, behavior unknown
2. **Performance Optimization** - Verify output unchanged after optimization
3. **API Compatibility** - Ensure responses remain stable
4. **Database Migration** - Verify query results unchanged

## Commands

| Command | Description |
|---------|-------------|
| `/golden-master capture <file>` | Capture current behavior |
| `/golden-master verify <file>` | Verify against snapshots |
| `/golden-master list` | List all captured snapshots |
| `/golden-master clean` | Remove old snapshots |

## Best Practices

1. **Capture before any changes** - Always capture first
2. **Use diverse inputs** - Cover edge cases
3. **Keep snapshots in version control** - Track changes
4. **Verify after each change** - Catch regressions early

---

**Next:** [Refactoring Workflow](Refactoring-Workflow) | **Back to:** [Phased Development](Phased-Development)
