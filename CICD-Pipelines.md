# CI/CD Pipelines

CCASP includes three GitHub Actions workflows for continuous integration, testing, and releases.

## Available Workflows

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| **CI** | `.github/workflows/ci.yml` | Push, PR | Lint, type-check, unit tests |
| **Integration Test** | `.github/workflows/integration-test.yml` | Push, PR | Full CCASP installation test |
| **Release** | `.github/workflows/release.yml` | Tags, Manual | npm publish, GitHub release |

## CI Workflow (ci.yml)

The main CI workflow runs on every push and pull request:

```yaml
# Triggers
on:
  push:
    branches: [master, main, develop]
  pull_request:
    branches: [master, main]

# Matrix testing
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    node: [18, 20, 22]
```

**What it does:**
1. Checks out code
2. Sets up Node.js (matrix of versions)
3. Installs dependencies
4. Runs linting (`npm run lint`)
5. Runs syntax validation (`npm test`)
6. Runs unit tests if present

## Integration Test Workflow

Tests actual CCASP installation in a fresh environment:

```
┌─────────────────────────────────────────────────────────────────┐
│                 Integration Test Flow                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Create temporary directory                                   │
│     └─ mkdir test-project && cd test-project                    │
│                                                                  │
│  2. Initialize Node project                                      │
│     └─ npm init -y                                              │
│                                                                  │
│  3. Install CCASP locally                                        │
│     └─ npm install ../claude-cli-advanced-starter-pack          │
│                                                                  │
│  4. Run init with skip-prompts (CI mode auto-detected)          │
│     └─ npx ccasp init --skip-prompts                            │
│                                                                  │
│  5. Run tech stack detection                                     │
│     └─ npx ccasp detect-stack                                   │
│                                                                  │
│  6. Verify outputs                                               │
│     └─ Check .claude/ folder created                            │
│     └─ Check tech-stack.json exists                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Release Workflow

Automated npm publishing on version tags:

```yaml
# Trigger on version tags
on:
  push:
    tags:
      - 'v*'
  workflow_dispatch:  # Manual trigger

# Publish steps
- run: npm publish
  env:
    NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**Secrets Required:**
- `NPM_TOKEN`: npm automation token for publishing

## CI Auto-Detection

CCASP automatically detects CI environments and adjusts behavior:

```javascript
function isCI() {
  return process.env.CI === 'true' ||
         process.env.GITHUB_ACTIONS === 'true' ||
         process.env.JENKINS_URL ||
         process.env.TRAVIS;
}
```

When running in CI:
- Interactive prompts are skipped
- Default feature preset is used
- No TTY-dependent operations

## Adding CI to Your Project

After running `ccasp init`, workflows are deployed to `.github/workflows/`:

```bash
# Initialize with CI enabled
ccasp init

# Or add CI later
ccasp wizard
# Select Advanced Options → Deploy Workflows
```

---

**Next:** [PR Merge Workflow](PR-Merge-Workflow) | **Back to:** [PM Tools Integration](PM-Tools-Integration)
