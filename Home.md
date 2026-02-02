# Claude CLI Advanced Starter Pack - Documentation

**Version 2.2.3** | Welcome to the CCASP documentation wiki. This toolkit supercharges your Claude Code CLI experience with agents, hooks, skills, and more.

## Quick Navigation

### User Guides
| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation and first steps |
| [CCASP Wizard](CCASP-Wizard) | Mobile-friendly setup wizard |
| [Creating New Projects](Creating-New-Projects) | Initialize CCASP in any project |
| [Vision & Epic System](Vision-Epic-System) | GitHub Epics and VDB |
| [PM Tools Integration](PM-Tools-Integration) | Linear, ClickUp, Jira |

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

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                CLAUDE CLI ADVANCED STARTER PACK              │
│                                                              │
│  PHASE 1: TERMINAL (No AI) ─────────────────────────────    │
│                                                              │
│  npm install → postinstall message → ccasp wizard            │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │ Tech Stack  │  │  Template   │  │   Feature   │          │
│  │  Detection  │→ │   Engine    │→ │  Selection  │          │
│  │ (file-based)│  │(no AI)      │  │(interactive)│          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                          ↓                                   │
│  ┌─────────────────────────────────────────────────┐        │
│  │              YOUR PROJECT (.claude/)             │        │
│  │  commands/ │ agents/ │ skills/ │ hooks/ │ docs/ │        │
│  └─────────────────────────────────────────────────┘        │
│                                                              │
│  PHASE 2: CLAUDE CODE CLI (AI-Powered) ─────────────────    │
│                                                              │
│  ┌─────────────────────────────────────────────────┐        │
│  │           CLAUDE CODE CLI (restart required)     │        │
│  │  /menu │ /ccasp-setup │ /github-update │ ...    │        │
│  │         ↑ These are AI-powered slash commands    │        │
│  └─────────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────────┘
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
