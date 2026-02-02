# Creating a New Project with CCASP

This guide covers setting up CCASP from scratch in a new or existing project.

## Prerequisites

- Node.js 18+
- npm or yarn
- (Optional) `gh` CLI for GitHub integration
- (Optional) Claude Code CLI for AI-powered features

## Installation Methods

### Method 1: Global Install (Recommended)

```bash
# Install globally
npm install -g claude-cli-advanced-starter-pack

# Navigate to your project
cd /path/to/your-project

# Run the wizard for guided setup
ccasp wizard

# Or run init directly for faster setup
ccasp init
```

### Method 2: npx (No Install)

```bash
cd /path/to/your-project
npx claude-cli-advanced-starter-pack wizard
```

## The Init Command

The `ccasp init` command is the core deployment mechanism:

```bash
# Standard init with interactive prompts
ccasp init

# Force overwrite existing files
ccasp init --force

# Non-interactive mode (CI/CD friendly)
ccasp init --skip-prompts

# Dev mode for template testing
ccasp init --dev
```

## What Gets Created

After running `ccasp init`, your project gets:

```
.claude/
├── commands/              # Slash commands (markdown with YAML frontmatter)
│   ├── menu.md           # Interactive menu
│   ├── deploy-full.md    # Deployment command
│   └── ...               # 30+ commands
├── hooks/                 # Enforcement hooks
│   ├── file-guard.js     # Protected paths
│   └── ...               # 25+ hooks
├── skills/                # RAG-enhanced skills
├── agents/                # Agent definitions
├── config/                # Configuration files
│   └── tech-stack.json   # Detected tech stack
└── docs/                  # Auto-generated docs
```

## Feature Presets

During init, you can choose a preset:

| Letter | Preset | Features |
|--------|--------|----------|
| A | Minimal | Menu + help only |
| B | Standard | GitHub + phased dev (recommended) |
| C | Full | All features including deployment |
| D | Custom | Pick individual features |

## Tech Stack Detection

CCASP automatically detects your tech stack by scanning:

- `package.json` - Dependencies and scripts
- Config files - `tsconfig.json`, `vite.config.js`, etc.
- Directory structure - `src/`, `app/`, `pages/`, etc.

Results are saved to `.claude/config/tech-stack.json`.

## Post-Installation

1. **Restart Claude Code CLI** - Required for commands to appear
2. **Run `/menu`** - Access the interactive menu
3. **Configure GitHub** - Run `ccasp wizard` → GitHub Setup

---

**Next:** [Vision & Epic System](Vision-Epic-System) | **Back to:** [CCASP Wizard](CCASP-Wizard)
