# Forking & Local Development

This guide covers how to fork CCASP, set up a local development environment, and test changes before contributing.

## Forking the Repository

```bash
# 1. Fork on GitHub
# Go to https://github.com/evan043/claude-cli-advanced-starter-pack
# Click "Fork" button in top-right

# 2. Clone your fork
git clone https://github.com/YOUR-USERNAME/claude-cli-advanced-starter-pack.git
cd claude-cli-advanced-starter-pack

# 3. Add upstream remote
git remote add upstream https://github.com/evan043/claude-cli-advanced-starter-pack.git

# 4. Install dependencies
npm install
```

## Development Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                   Fork Development Workflow                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. SYNC WITH UPSTREAM                                           │
│     └─ git fetch upstream                                       │
│     └─ git checkout master                                      │
│     └─ git merge upstream/master                                │
│                                                                  │
│  2. CREATE FEATURE BRANCH                                        │
│     └─ git checkout -b feature/your-feature-name                │
│                                                                  │
│  3. MAKE CHANGES                                                 │
│     └─ Edit files in src/, templates/, or bin/                  │
│     └─ Test with `npm run lint` and `npm test`                  │
│                                                                  │
│  4. TEST LOCALLY                                                 │
│     └─ npm link (creates global symlink)                        │
│     └─ ccasp --version (verify your changes)                    │
│     └─ Test in a separate project directory                     │
│                                                                  │
│  5. COMMIT AND PUSH                                              │
│     └─ git add .                                                │
│     └─ git commit -m "feat: your feature description"           │
│     └─ git push origin feature/your-feature-name                │
│                                                                  │
│  6. CREATE PULL REQUEST                                          │
│     └─ Open PR from your fork to upstream                       │
│     └─ Fill in PR template                                      │
│     └─ Wait for CI checks                                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Local Testing with npm link

```bash
# In your CCASP clone directory
npm link

# In a test project directory
cd /path/to/test-project
ccasp wizard    # Uses your local version

# Unlink when done
npm unlink -g claude-cli-advanced-starter-pack
```

## Keeping Your Fork Updated

```bash
# Fetch latest changes from upstream
git fetch upstream

# Merge into your master branch
git checkout master
git merge upstream/master

# Push to your fork
git push origin master

# Rebase feature branch (if working on one)
git checkout feature/your-feature
git rebase master
```

## Project Structure

```
claude-cli-advanced-starter-pack/
├── bin/
│   ├── gtask.js          # CLI entry point
│   └── postinstall.js    # npm install message
├── src/
│   ├── commands/         # Command implementations
│   ├── cli/              # Interactive menu
│   ├── github/           # GitHub API wrapper
│   ├── agents/           # Agent generator
│   └── utils/            # Template engine, validators
├── templates/
│   ├── commands/         # Slash command templates
│   ├── hooks/            # Hook templates
│   └── skills/           # Skill templates
└── tests/
    └── golden-master/    # API contract tests
```

---

**Next:** [Development Mode](Development-Mode) | **Back to:** [Refactoring Workflow](Refactoring-Workflow)
