# Neovim UI Testing Framework

Deterministic headless testing for the nvim-ccasp Neovim plugin, with Claude Code CLI workflow automation for test/debug/fix cycles.

## Overview

The nvim-ccasp plugin supports two layout modes:
- **Classic**: Sidebar + terminal split
- **Appshell**: Full chrome with icon rail, flyout, header, footer, content zone, and optional right panel

This testing framework validates both layouts using headless Neovim and plenary.nvim.

## Prerequisites

- Neovim 0.9+ installed and in PATH
- plenary.nvim installed
- PowerShell 5+ (Windows) or bash (Linux/macOS)

```bash
# Install plenary.nvim
git clone https://github.com/nvim-lua/plenary.nvim ~/.local/share/nvim/site/pack/testing/start/plenary.nvim
```

## Running Tests

### Full Test Suite
```powershell
./scripts/nvim-test.ps1
```

### Smoke Tests Only
```powershell
./scripts/nvim-smoke.ps1
```

### Single File
```powershell
nvim --headless -c "PlenaryBustedFile nvim-ccasp/tests/layout_spec.lua"
```

### Capture Layout Snapshot
```powershell
./scripts/nvim-snapshot.ps1
```

### From Inside Neovim
```vim
:lua require("ccasp.test").smoke()       " Run smoke test
:lua require("ccasp.test").snap()        " Capture snapshot
:lua require("ccasp.test").test_all()    " Run all example tests
:lua require("ccasp.test").help()        " Show available commands
```

## Test Categories

### Smoke Tests (`ui_smoke_spec.lua`)
- Plugin loads without errors
- Appshell opens with correct zones
- Flyout toggles correctly
- Close tears down cleanly

### Keymap Tests (`keymaps_spec.lua`)
- Ctrl+B toggle rail
- Alt+1-5 section navigation
- All CcaspXxx commands exist and execute

### Layout Tests (`layout_spec.lua`)
- All 6 zones present (icon_rail, header, footer, content, flyout, right_panel)
- Icon rail width = 3 columns
- Content fills remaining space
- Correct z-indexing

## Test Utilities

### driver.lua — UI Automation
```lua
local driver = require("ccasp.test.driver")
driver.open("appshell")          -- Open CCASP
driver.select_section(2)         -- Click icon rail section
driver.open_flyout("terminal")   -- Open flyout
driver.close_flyout()            -- Close flyout
driver.toggle_right_panel()      -- Toggle right panel
driver.full_smoke()              -- Run 14-step smoke traversal
driver.close()                   -- Close everything
```

### snapshot.lua — Layout Capture
```lua
local snapshot = require("ccasp.test.snapshot")
local snap = snapshot.capture()         -- Capture current state
snapshot.print(snap)                    -- Pretty-print
snapshot.to_file(snap, "output.txt")    -- Save to file
local changes = snapshot.diff(s1, s2)   -- Compare snapshots
snapshot.print_diff(changes)            -- Print differences
```

### Snapshot Output Format
```
=== CCASP Layout Snapshot ===
Timestamp: 2026-02-06 20:30:00
Editor: 120 cols x 40 lines

Windows (5 total, 3 floating):
  [1001] main      | 120x40 | normal     | active
  [1002] icon_rail | 3x36   | float(0,0) | z:50
  [1003] header    | tabline
  [1004] footer    | 120x2  | float(37,0)| z:50
  [1005] flyout    | 35x36  | float(1,3) | z:60
```

## Claude Workflow Commands

| Command | Description |
|---------|-------------|
| `/ui-test` | Run full test suite with nvim-test-runner agent |
| `/ui-smoke` | Quick smoke test |
| `/ui-snapshot` | Capture layout and compare against previous |
| `/ui-bug` | Generate structured bug report |
| `/ui-fix` | Guided debug/fix with ui-debugger agent |
| `/repo-guard` | Pre-commit quality gate |

## Agent Roles

| Agent | Role | Boundary |
|-------|------|----------|
| **nvim-test-runner** | Execute tests, parse output | Read-only |
| **ui-driver** | Drive UI, validate windows | Read-only on production code |
| **ui-debugger** | Diagnose and fix bugs | Can modify code |

### Delegation Flow
```
/ui-test → nvim-test-runner (runs tests)
  └→ [failure] → ui-debugger (diagnoses)
       └→ [needs repro] → ui-driver (drives UI)
       └→ [applies fix] → re-runs tests
```

## Hooks

| Hook | Trigger | Action |
|------|---------|--------|
| `nvim-after-edit-test` | After editing `*.lua` | Auto-runs smoke tests |
| `agent-limit-compact` | Before spawning agents | Limits to 3 concurrent |

## File Locations

```
nvim-ccasp/
  lua/ccasp/test/
    driver.lua       # UI automation (534 lines)
    snapshot.lua      # Layout capture (512 lines)
    example.lua       # Usage examples (184 lines)
    init.lua          # Entry point (129 lines)
    README.md         # API docs (363 lines)
    QUICKSTART.md     # 5-minute guide
  tests/
    minimal_init.lua  # Headless test init
    helpers.lua       # Test utilities
    ui_smoke_spec.lua # Smoke tests
    keymaps_spec.lua  # Keymap validation
    layout_spec.lua   # Layout tests
    artifacts/        # Snapshots and logs
scripts/
  nvim-test.ps1      # Full runner
  nvim-smoke.ps1     # Smoke runner
  nvim-snapshot.ps1  # Snapshot capture
```

## Tips

1. **Timing flakes**: Use `vim.wait()` with polling, not `vim.defer_fn`
2. **Headless mode**: Don't rely on visual output — use `nvim_list_wins()` + `nvim_win_get_config()`
3. **Cleanup**: Always close all floating windows in `after_each`
4. **Plugin load order**: Use `minimal_init.lua` to control sequence

## Related Pages

- [Neovim Plugin](Neovim-Plugin) — Core plugin features and architecture
- [Ralph Loop Testing](Ralph-Loop-Testing) — Continuous test-fix cycles
- [Golden Master Testing](Golden-Master-Testing) — Characterization tests
