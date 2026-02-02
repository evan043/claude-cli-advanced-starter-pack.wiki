# Development Mode

Development Mode (`--dev` flag) enables rapid template iteration without reinstalling the package. Essential for template developers.

## When to Use Dev Mode

Use dev mode when:
- Developing new command templates
- Testing placeholder replacements
- Iterating on hook implementations
- Debugging template processing

## Running in Dev Mode

```bash
# Standard init (normal installation)
ccasp init

# Dev mode (uses templates directly from package directory)
ccasp init --dev
```

## How Dev Mode Works

```
┌─────────────────────────────────────────────────────────────────┐
│                     Dev Mode Workflow                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  NORMAL MODE                         DEV MODE                    │
│  ─────────────                       ────────                    │
│                                                                  │
│  1. Read templates/                  1. Read templates/          │
│  2. Process placeholders             2. Load existing tech-stack │
│  3. Copy to .claude/                 3. Process placeholders     │
│  4. Done                             4. OVERWRITE .claude/       │
│                                      5. Show DEV MODE header     │
│  (Requires npm install               (Instant - no reinstall)   │
│   to see changes)                                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Dev Mode Requirements

1. **Existing `.claude/` folder** - Run normal `ccasp init` first
2. **Existing `tech-stack.json`** - Must have been generated previously
3. **Package directory access** - Must run from CCASP clone

## Dev Mode Session Example

```bash
# Initial setup (one-time)
cd my-test-project
ccasp init

# Now iterate on templates
cd ~/claude-cli-advanced-starter-pack

# Edit a template
vim templates/commands/menu.template.md

# Apply changes instantly
ccasp init --dev

# Changes reflected immediately in my-test-project/.claude/commands/
```

## DEV MODE Output

When running in dev mode, you'll see:

```
╔═══════════════════════════════════════════════════════════════╗
║                       DEV MODE ACTIVE                          ║
╠═══════════════════════════════════════════════════════════════╣
║  Project: my-test-project                                      ║
║  Tech Stack: Node.js + React + PostgreSQL                      ║
║  Templates: 34 commands, 26 hooks, 5 skills                   ║
╚═══════════════════════════════════════════════════════════════╝

[DEV] Regenerating commands from templates...
[DEV] Updated: menu.md
[DEV] Updated: deploy-full.md
[DEV] Complete! Changes applied to .claude/
```

## Tips for Template Development

1. **Use a dedicated test project** - Keep one project for template testing
2. **Run lint after changes** - `npm run lint` catches syntax errors
3. **Check placeholder replacement** - Verify `{{variable}}` substitution works
4. **Test conditionals** - Ensure `{{#if}}` blocks render correctly
5. **Validate YAML frontmatter** - Commands need valid frontmatter

---

**Next:** [Contributing](Contributing) | **Back to:** [Forking & Development](Forking-Development)
