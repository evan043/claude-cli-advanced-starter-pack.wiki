# PM Tools Integration

CCASP supports integration with popular project management tools to sync your epics, roadmaps, and tasks across platforms.

## Supported PM Tools

| Tool | Auth Method | API Key Required | Hierarchy Support |
|------|-------------|------------------|-------------------|
| **GitHub** | GitHub CLI (`gh`) | No | Issues, Projects, Labels |
| **Jira** | Basic Auth | Yes | Epics, Stories, Tasks, Subtasks |
| **Linear** | Bearer Token | Yes | Projects, Issues, Sub-issues |
| **ClickUp** | API Key | Yes | Folders, Lists, Tasks, Subtasks |

## Hierarchy Mapping

CCASP maps its internal hierarchy to each PM tool:

| CCASP Layer | GitHub | Jira | Linear | ClickUp |
|-------------|--------|------|--------|---------|
| **Epic** | Issue + epic label | Epic | Project | Folder |
| **Roadmap** | Issue + roadmap label | Story | Issue | List |
| **Phase** | Issue + phase label | Task | Issue | Task |
| **Task** | Checklist/Comment | Subtask | Sub-issue | Subtask |

## Setting Up Integrations

### Using the Integration Wizard

```bash
ccasp wizard
# Select option 3: GitHub Setup
# Choose your PM tools to configure
```

### Manual Configuration

Create `.claude/integrations/config.json`:

```json
{
  "github": {
    "enabled": true,
    "owner": "your-username",
    "repo": "your-repo",
    "project_number": null,
    "sync_direction": "bidirectional"
  },
  "jira": {
    "enabled": false,
    "base_url": "",
    "project_key": "",
    "api_token": "",
    "email": ""
  },
  "linear": {
    "enabled": false,
    "api_key": "",
    "team_key": ""
  },
  "clickup": {
    "enabled": false,
    "api_key": "",
    "workspace_id": "",
    "space_id": ""
  }
}
```

## Configuring Each Tool

### GitHub (Default)

GitHub integration uses the `gh` CLI and requires no API key:

```bash
# Authenticate with GitHub CLI
gh auth login

# Verify authentication
gh auth status
```

### Jira

1. **Generate API Token**: [Atlassian API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
2. **Get your Project Key**: Found in your Jira project URL

### Linear

1. **Generate API Key**: [Linear Settings → API](https://linear.app/settings/api)
2. **Get your Team Key**: Found in your Linear team URL

### ClickUp

1. **Generate API Key**: [ClickUp Settings → Apps](https://app.clickup.com/settings/apps)
2. **Get IDs**: Use the ClickUp API or find in URLs

## Status Mapping

CCASP automatically maps statuses between platforms:

| CCASP Status | GitHub | Jira | Linear | ClickUp |
|--------------|--------|------|--------|---------|
| `pending` | Open | To Do | Backlog | To Do |
| `in_progress` | Open + label | In Progress | In Progress | In Progress |
| `completed` | Closed | Done | Done | Complete |
| `blocked` | Open + blocked label | Blocked | Blocked | Blocked |

## Sync Directions

| Direction | Behavior |
|-----------|----------|
| `outbound` | CCASP → PM Tool (read local, push to external) |
| `bidirectional` | Two-way sync (changes in either system are synced) |

## Security Considerations

**Never commit API tokens to version control!**

```bash
# .env file (add to .gitignore)
JIRA_API_TOKEN=your-token
LINEAR_API_KEY=lin_api_xxx
CLICKUP_API_KEY=pk_xxx
```

## Best Practices

1. **Start with GitHub** - It's the default and requires no API keys
2. **Use Environment Variables** - Store API tokens in `.env`
3. **Enable One at a Time** - Test each integration before adding another
4. **Use `outbound` First** - Start with one-way sync to avoid conflicts

---

**Next:** [CI/CD Pipelines](CICD-Pipelines) | **Back to:** [Vision & Epic System](Vision-Epic-System)
