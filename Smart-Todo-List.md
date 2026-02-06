# Smart Todo List

> Quick-add todos with AI auto-paraphrasing, browse with an interactive menu, and let Claude suggest the best workflow when you're ready to work on an item.

## Overview

The Smart Todo List gives you a persistent, cross-platform todo system that works in both the Claude CLI and Neovim. Items are stored in `.claude/todos.json` and shared between both interfaces.

**Key innovation:** When you select "Work on item", Claude analyzes the todo and suggests whether it should become a Vision, Epic, Roadmap, Phase-Dev Plan, or Task List — then routes you to the right workflow with a single confirmation.

## Commands

### `/todo-add` — Quick Add

```bash
/todo-add fix the login redirect bug on mobile devices
/todo-add add dark mode toggle to settings page
/todo-add refactor auth middleware to use JWT
/todo-add                    # Interactive mode
```

**What happens:**
1. Claude paraphrases your input to a 5-6 word title
2. Original text stored as expandable detail
3. Priority auto-detected from keywords (urgent/blocker → critical)
4. You confirm or edit before saving

**Example:**
```
Input:  "I need to refactor the authentication middleware to use JSON Web Tokens instead of session cookies"
Title:  "Refactor auth middleware to JWT"
Detail: (original text stored for reference)
```

### `/todo` — Smart Todo Manager

```bash
/todo                    # Interactive menu
/todo list               # List all todos
/todo work a1b2c3d4      # Start working on item
/todo complete a1b2c3d4  # Mark as completed
/todo delete a1b2c3d4    # Delete an item
```

**Menu view:**
```
╔═══════════════════════════════════════════════════╗
║  Todo List (5 items)                              ║
╠═══════════════════════════════════════════════════╣
║                                                   ║
║  PENDING (3)                                      ║
║  ○ [a1b2] Fix login redirect on mobile            ║
║  ○ [c3d4] Add dark mode settings toggle           ║
║  ○ [e5f6] Refactor auth middleware JWT    ★ high  ║
║                                                   ║
║  IN PROGRESS (1)                                  ║
║  ◉ [g7h8] Build user dashboard charts             ║
║                                                   ║
║  COMPLETED (1)                                    ║
║  ✓ [i9j0] Setup CI/CD pipeline                    ║
║                                                   ║
╚═══════════════════════════════════════════════════╝
```

## AI Intent Detection ("Work on Item")

The core feature. When you select an item to work on, Claude:

1. **Analyzes** the title and detail text
2. **Guesses** your intent based on scope, complexity, and keywords
3. **Recommends** the best CCASP workflow
4. **Lets you choose** — confirm, elaborate, or pick a different workflow

### Routing Logic

| Signal | Suggested Workflow |
|--------|-------------------|
| Large scope ("build", "create system", "platform") | Vision or Epic |
| Multi-phase ("refactor", "migrate", "integrate") | Phase-Dev Plan |
| Project tracking needed | Epic (GitHub issues) |
| Long-term planning | Roadmap |
| Small/focused task | Task List |
| Trivial change ("fix typo", "change color") | Just do it |

### Example

```
Todo: "Build user dashboard with charts and analytics"

Claude says:
  → Phase Development Plan (Recommended)
    This has 3-4 distinct phases: data layer, chart
    components, dashboard layout, and polish.

  Other options:
    • Vision     - Autonomous MVP (larger scope)
    • Epic       - GitHub Epic with sub-issues
    • Roadmap    - Multi-milestone planning
    • Task List  - Simple checklist (smaller scope)
    • Just do it - Skip planning, start coding
```

## Neovim Integration

Three ways to access todos from Neovim:

### Sidebar Section
Todo items appear in the nvim-ccasp sidebar with priority indicators and quick-action keybindings.

### Floating Panel
Full todo management in a centered floating window:
- `Enter` — Work on item (routes to Claude CLI)
- `a` — Quick add new todo
- `d` — Show detail
- `c` — Mark complete
- `x` — Delete (with confirmation)
- `r` — Refresh
- `q` — Close

### Telescope Picker
Fuzzy-find todos with live markdown preview:
- `Enter` — Work on selected todo
- `Ctrl-d` — Show detail
- `Ctrl-x` — Mark complete
- `Ctrl-a` — Quick add

### Setup

```lua
-- Floating panel
require("ccasp.panels.todos").toggle()

-- Telescope picker
require("ccasp.todos_telescope").pick()

-- Keybinding suggestions
vim.keymap.set("n", "<leader>ct", require("ccasp.panels.todos").toggle)
vim.keymap.set("n", "<leader>cT", require("ccasp.todos_telescope").pick)
```

## Data Schema

All todos stored in `.claude/todos.json`:

```json
{
  "todos": [
    {
      "id": "a1b2c3d4",
      "title": "Fix login redirect on mobile",
      "detail": "fix the login redirect bug on mobile devices when using Safari",
      "status": "pending",
      "priority": "medium",
      "tags": [],
      "created_at": "2026-02-06T12:00:00Z",
      "updated_at": "2026-02-06T12:00:00Z",
      "completed_at": null,
      "routed_to": null,
      "route_ref": null
    }
  ],
  "metadata": {
    "version": "1.0.0",
    "last_modified": "2026-02-06T12:00:00Z",
    "total_items": 1
  }
}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | 8-char unique identifier |
| `title` | string | Auto-paraphrased 5-6 word title |
| `detail` | string | Original verbose description |
| `status` | enum | `pending`, `in_progress`, `completed` |
| `priority` | enum | `low`, `medium`, `high`, `critical` |
| `tags` | string[] | User-defined tags |
| `routed_to` | string? | Workflow type after "Work on" |
| `route_ref` | string? | Slug/ID of created workflow item |

## Priority Auto-Detection

| Keywords | Priority |
|----------|----------|
| urgent, critical, ASAP, blocker | `critical` |
| important, high priority, P1, soon | `high` |
| nice to have, low priority, someday | `low` |
| (default) | `medium` |

## Related Commands

- [`/create-task-list`](Create-Task-List) — Full task list with GitHub integration
- [`/vision-init`](Vision-Epic-System) — Autonomous MVP development
- [`/create-github-epic`](Vision-Epic-System) — GitHub Epic creation
- [`/create-roadmap`](Phased-Development) — Multi-milestone planning
- [`/phase-dev-plan`](Phased-Development) — Phased development planning

---

*Added in v2.6.1*
