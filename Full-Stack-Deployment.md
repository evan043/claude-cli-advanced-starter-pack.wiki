# Full-Stack Deployment

The `/deploy-full` command orchestrates parallel frontend and backend deployments.

## Quick Start

```bash
# Deploy both frontend and backend
/deploy-full

# Deploy only backend
/deploy-full --backend-only

# Deploy only frontend
/deploy-full --frontend-only
```

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    /deploy-full Workflow                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                   PRE-FLIGHT CHECKS                      │    │
│  │  1. Check for uncommitted changes                        │    │
│  │  2. Verify on correct branch                             │    │
│  │  3. Run lint/type-check                                  │    │
│  │  4. Run quick tests                                      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                            │                                     │
│                            ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │               PARALLEL DEPLOYMENT                         │   │
│  │                                                           │   │
│  │   ┌─────────────────┐      ┌─────────────────┐          │   │
│  │   │ BACKEND (Railway)│      │FRONTEND (CF)   │          │   │
│  │   ├─────────────────┤      ├─────────────────┤          │   │
│  │   │ 1. Trigger via   │      │ 1. npm run build│          │   │
│  │   │    MCP deploy   │      │ 2. Delete dist/ │          │   │
│  │   │ 2. Wait for     │      │ 3. wrangler     │          │   │
│  │   │    build        │      │    pages deploy │          │   │
│  │   │ 3. Verify health│      │ 4. Verify deploy│          │   │
│  │   └─────────────────┘      └─────────────────┘          │   │
│  │            │                        │                     │   │
│  │            └──────────┬─────────────┘                    │   │
│  │                       ▼                                   │   │
│  │            ┌─────────────────────┐                       │   │
│  │            │   POST-DEPLOY       │                       │   │
│  │            │   VERIFICATION      │                       │   │
│  │            └─────────────────────┘                       │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Backend Deployment (Railway)

Uses MCP server for Railway deployments:

```javascript
// Trigger deployment
mcp__railway-mcp-server__deployment_trigger({
  projectId: "your-project-id",
  environmentId: "your-env-id",
  serviceId: "your-service-id"
})

// Check deployment status
mcp__railway-mcp-server__deployment_status({...})

// View deployment logs
mcp__railway-mcp-server__deployment_logs({...})
```

## Frontend Deployment (Cloudflare)

Uses wrangler CLI for Cloudflare Pages:

```bash
# Build frontend
npm run build

# Deploy to Cloudflare Pages
npx wrangler pages deploy dist --project-name=your-project
```

## Cache Busting Protocol

For frontend deployments, CCASP implements cache busting:

1. **Delete `/dist` folder** before build
2. **Run fresh build** with `npm run build`
3. **Deploy** with wrangler
4. **Verify** deployed SHA matches local commit

## Configuration

Set up deployment targets in `tech-stack.json`:

```json
{
  "deployment": {
    "backend": {
      "platform": "railway",
      "projectId": "your-project-id",
      "environmentId": "your-env-id",
      "serviceId": "your-service-id"
    },
    "frontend": {
      "platform": "cloudflare",
      "projectName": "your-cf-project"
    }
  }
}
```

---

**Next:** [Ralph Loop Testing](Ralph-Loop-Testing) | **Back to:** [PR Merge Workflow](PR-Merge-Workflow)
