# Claude CLI Advanced Starter Pack - Documentation

**Version 2.11.1** | Welcome to the CCASP documentation wiki. This toolkit supercharges your Claude Code CLI experience with agents, hooks, skills, and more.

## Quick Navigation

### User Guides
| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation and first steps |
| [CCASP Wizard](CCASP-Wizard) | Mobile-friendly setup wizard |
| [Creating New Projects](Creating-New-Projects) | Initialize CCASP in any project |
| [Vision & Epic System](Vision-Epic-System) | GitHub Epics and VDB |
| [PM Tools Integration](PM-Tools-Integration) | Linear, ClickUp, Jira |
| [Neovim Plugin (nvim-ccasp)](Neovim-Plugin) | Multi-session Claude CLI in Neovim |
| [Website Intelligence (Site-Intel)](Site-Intelligence) | 5-layer site analysis MCP server |
| [Competitor Research & Build Mode](Competitor-Research-Build-Mode) | B2C MVP vs Enterprise B2B tier selection |

### Workflow Guides
| Page | Description |
|------|-------------|
| [CI/CD Pipelines](CICD-Pipelines) | GitHub Actions workflows |
| [PR Merge Workflow](PR-Merge-Workflow) | 9-phase merge process |
| [Full-Stack Deployment](Full-Stack-Deployment) | Railway + Cloudflare deploys |
| [Ralph Loop Testing](Ralph-Loop-Testing) | Continuous test-fix cycles |
| [Phased Development](Phased-Development) | PROGRESS.json tracking |
| [Golden Master Testing](Golden-Master-Testing) | Characterization tests |
| [Refactoring Workflow](Refactoring-Workflow) | 8-step refactoring process |

### Developer Guides
| Page | Description |
|------|-------------|
| [Forking & Development](Forking-Development) | Local development setup |
| [Development Mode](Development-Mode) | Template iteration with --dev |
| [Contributing](Contributing) | How to contribute to CCASP |
| [npm Updates & Backup](npm-Updates-Backup) | Smart updates and backups |

### Technical Reference
| Page | Description |
|------|-------------|
| [Agents](Agents) | L1/L2/L3 agent hierarchy |
| [Hooks](Hooks) | PreToolUse, PostToolUse, UserPromptSubmit |
| [Skills](Skills) | RAG-enhanced skill packages |
| [Templates](Templates) | Template engine and placeholders |
| [Features](Features) | Optional features in detail |
| [MCP Servers](MCP-Servers) | Model Context Protocol integration |
| [CLAUDE.md Guide](CLAUDE-MD-Guide) | Best practices for CLAUDE.md |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

## What's New in v2.11.1

### Competitor Research & MVP Build Mode
Optional competitive intelligence during project setup:
- **6-phase competitor research** via `/research-competitor` (discovery, features, pricing, tech, sentiment, gaps)
- **B2C MVP vs Enterprise B2B** build tier selection with auto-configured feature toggles
- **Compliance check** on discovered competitors for IP protection
- **Tier-specific roadmap phases** in `/phase-dev-plan` and `/create-roadmap`
- **Neovim panel**: New "MARKET RESEARCH" section with `competitor_research` toggle
- See [Competitor Research & Build Mode](Competitor-Research-Build-Mode) for full documentation

---

## What's New in v2.5.0

### Neovim Plugin Refactoring (7-Phase)
Complete modular rewrite of the nvim-ccasp Neovim plugin:
- **39 Lua files** analyzed, **16 refactored**, **10 new modules** created
- **sidebar.lua**: 1,718 -> 831 lines (-52%), decomposed into renderers, keybindings, helpers
- **browser_tabs.lua**: 1,436 -> 1,267 lines with unified picker_popup factory
- **5 panel modules** share new `panels/helpers.lua` (15 reusable functions)
- **7 infrastructure modules** cleaned up with helper extraction
- Final health score: **87/100** with 0 broken requires

### Website Intelligence System (Site-Intel)
5-layer MCP server for comprehensive site analysis:
- **Discovery**: Crawl pages, parse routes, Lighthouse audits, accessibility checks
- **Summarizer**: AI-powered page content analysis
- **Graph**: Site structure and link map builder
- **Memory**: ChromaDB-backed persistent knowledge store
- **Judgment**: Recommendation engine with scoring
- Web dashboard and CLI commands included

### Anthropic MCP Registry API
Official MCP server discovery integrated:
- Browse 50+ verified MCP servers from Anthropic's registry
- Auto-recommend servers matching your tech stack
- One-command install with API key hooks
- New adapters: PostgreSQL, Sentry, Serena

### JS Module Decomposition (Epic 3)
Codebase cleanup across 3 phases:
- 20 files decomposed into 74 focused submodules
- New shared utilities: `json-io.js`, `constants.js`, `index.js`
- 15+ new test files for expanded coverage

## Architecture Overview

```
+-------------------------------------------------------------+
|                CLAUDE CLI ADVANCED STARTER PACK              |
|                                                              |
|  PHASE 1: TERMINAL (No AI) -----------------------------    |
|                                                              |
|  npm install -> postinstall message -> ccasp wizard          |
|                                                              |
|  +--------------+  +--------------+  +--------------+        |
|  | Tech Stack   |  |  Template    |  |  Feature     |        |
|  | Detection    |->|  Engine      |->|  Selection   |        |
|  | (file-based) |  | (no AI)      |  | (interactive)|        |
|  +--------------+  +--------------+  +--------------+        |
|                          |                                   |
|  +---------------------------------------------------+      |
|  |              YOUR PROJECT (.claude/)               |      |
|  |  commands/ | agents/ | skills/ | hooks/ | docs/   |      |
|  +---------------------------------------------------+      |
|                                                              |
|  PHASE 2: CLAUDE CODE CLI (AI-Powered) -----------------    |
|                                                              |
|  +---------------------------------------------------+      |
|  |           CLAUDE CODE CLI (restart required)       |      |
|  |  /menu | /ccasp-setup | /github-update | ...      |      |
|  |         ^ These are AI-powered slash commands      |      |
|  +---------------------------------------------------+      |
+-------------------------------------------------------------+
```

## Two Types of Commands

| Type | Where to Run | Example | AI Required? |
|------|--------------|---------|--------------|
| **Terminal Commands** | Your shell | `ccasp wizard` | No |
| **Slash Commands** | Inside Claude Code CLI | `/menu` | Yes |

## Quick Start

```bash
# 1. Install
npm install -g claude-cli-advanced-starter-pack

# 2. Run setup (creates .claude/ folder)
ccasp wizard

# 3. Restart Claude Code CLI

# 4. Use slash commands inside Claude
/menu
```

## Support

- [GitHub Issues](https://github.com/evan043/claude-cli-advanced-starter-pack/issues)
- [Full Documentation (docs/WIKI.md)](https://github.com/evan043/claude-cli-advanced-starter-pack/blob/master/docs/WIKI.md)
