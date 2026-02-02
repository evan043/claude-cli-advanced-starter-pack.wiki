# Getting Started with CCASP Wizard

The CCASP Wizard is a mobile-friendly, vibe-code optimized setup flow that guides you through CCASP installation with minimal typing.

## When to Use the Wizard

Use `ccasp wizard` when:
- Setting up CCASP for the first time in a project
- You want a guided, interactive experience
- You're using a mobile device or prefer numbered menu options

## Running the Wizard

```bash
# From any project directory
ccasp wizard

# Or after global install
npx ccasp wizard
```

## Wizard Menu Options

```
╔═══════════════════════════════════════════════════════════════╗
║                    CCASP Setup Wizard                          ║
╠═══════════════════════════════════════════════════════════════╣
║  1. Quick Start (Auto-detect)   - Scans your project, picks   ║
║                                   relevant features             ║
║  2. Full Setup (All features)   - Installs everything          ║
║  3. GitHub Setup                - Configure GitHub + PM tools  ║
║  4. Advanced Options            - Templates, releases, removal ║
║  5. Happy.engineering           - Mobile app integration       ║
║  6. Exit                                                        ║
╚═══════════════════════════════════════════════════════════════╝
```

## Quick Start Flow

1. **Select Option 1** → Quick Start
2. Wizard detects your tech stack (React, Node, Python, etc.)
3. Shows recommended features based on detection
4. Installs selected features automatically
5. Generates `.claude/` folder with commands and hooks

## Post-Wizard Steps

After the wizard completes:

1. **Restart Claude Code CLI** - Required for new commands to appear
2. **Run `/menu`** - Access the interactive menu for further configuration
3. **Explore slash commands** - Type `/` to see all available commands

## Advanced Options Submenu

```
Advanced Options:
  V. View Available Templates
  B. Browse Prior Releases
  R. Remove CCASP from Project
  X. Return to Main Menu
```

---

**Next:** [Creating New Projects](Creating-New-Projects) | **Back to:** [Home](Home)
