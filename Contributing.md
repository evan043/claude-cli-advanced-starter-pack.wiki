# Contributing to CCASP

This guide covers how to contribute to CCASP effectively.

## Prerequisites

- Node.js 18+
- npm
- Git
- GitHub CLI (`gh`) for testing GitHub features

## Setting Up Development Environment

```bash
# Clone and install
git clone https://github.com/evan043/claude-cli-advanced-starter-pack.git
cd claude-cli-advanced-starter-pack
npm install

# Verify setup
npm run lint    # Should pass with no errors
npm test        # Should output "Syntax OK"
```

## Available npm Scripts

| Script | Purpose |
|--------|---------|
| `npm start` | Run CLI (`node bin/gtask.js`) |
| `npm run lint` | ESLint on src/ |
| `npm test` | Syntax validation on entry points |
| `npm run test:golden` | Run golden master tests |
| `npm run test:golden:capture` | Capture golden master snapshots |
| `npm run test:golden:verify` | Verify against golden master |
| `npm run test:detect` | Test tech stack detection |

## Contribution Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                   Contribution Workflow                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. FIND OR CREATE ISSUE                                         │
│     └─ Check existing issues first                              │
│     └─ Create issue if new feature/bug                          │
│                                                                  │
│  2. FORK AND BRANCH                                              │
│     └─ Fork repository                                          │
│     └─ Create feature branch from master                        │
│     └─ Branch naming: feature/, fix/, docs/                     │
│                                                                  │
│  3. MAKE CHANGES                                                 │
│     └─ Follow existing code style                               │
│     └─ Add/update tests if applicable                           │
│     └─ Update documentation if needed                           │
│                                                                  │
│  4. TEST LOCALLY                                                 │
│     └─ npm run lint                                             │
│     └─ npm test                                                 │
│     └─ npm link + manual testing                                │
│                                                                  │
│  5. COMMIT                                                       │
│     └─ Use conventional commits                                 │
│     └─ feat:, fix:, docs:, refactor:, test:                     │
│                                                                  │
│  6. OPEN PULL REQUEST                                            │
│     └─ Reference issue number                                   │
│     └─ Describe changes                                         │
│     └─ Add screenshots if UI changes                            │
│                                                                  │
│  7. ADDRESS FEEDBACK                                             │
│     └─ Respond to review comments                               │
│     └─ Push fixes to same branch                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Commit Message Format

Use conventional commits:

```
feat: add new slash command for database migrations
fix: resolve template placeholder not replacing in conditionals
docs: update WIKI with PM tools integration guide
refactor: modularize detect-tech-stack.js into smaller functions
test: add golden master tests for agent generation
chore: update dependencies
```

## Areas for Contribution

| Area | Description | Difficulty |
|------|-------------|------------|
| **Templates** | New command/hook/skill templates | Easy |
| **Documentation** | WIKI, README improvements | Easy |
| **Tech Detection** | New framework patterns | Medium |
| **Bug Fixes** | Issue tracker bugs | Medium |
| **New Features** | Major functionality | Hard |
| **Core Refactoring** | Architecture changes | Hard |

## Code Style Guidelines

1. **ES Modules** - Use `import`/`export` syntax
2. **Async/Await** - Prefer over callbacks/promises
3. **Error Handling** - Use try/catch with meaningful messages
4. **Comments** - Add JSDoc for exported functions
5. **Line Length** - Keep under 100 characters
6. **Naming** - camelCase for functions, PascalCase for classes

---

**Next:** [npm Updates & Backup](npm-Updates-Backup) | **Back to:** [Development Mode](Development-Mode)
