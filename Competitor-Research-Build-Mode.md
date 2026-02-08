# Competitor Research & MVP Build Mode

Optional competitive intelligence workflow during CCASP project setup that analyzes competitors, validates compliance, and lets you choose between B2C MVP or Enterprise B2B build tiers.

## Overview

When enabled via the nvim-ccasp Project Configuration panel, this feature adds **Step 1.8** to `/project-implementation-for-ccasp` with:

1. **6-phase competitor research** via `/research-competitor`
2. **Compliance validation** on discovered competitors
3. **Build tier selection** (B2C MVP vs Enterprise B2B)
4. **Auto-configuration** of feature toggles based on tier
5. **Tier-specific roadmap phase ordering**

## Enabling the Feature

### Via Neovim Panel

1. Open nvim-ccasp Project Configuration panel
2. Navigate to **MARKET RESEARCH** section
3. Toggle **Competitor Research → Build Mode** to ON
4. Run `/project-implementation-for-ccasp`

### Via Config File

Edit `~/.ccasp/project-config.json`:

```json
{
  "features": {
    "competitor_research": true
  }
}
```

## Workflow (Step 1.8)

### 1.8a. Research or Skip

You're asked whether to run competitive intelligence now or skip. Skipping saves `competitorResearch: { enabled: false, skipped: true }` to tech-stack.json.

### 1.8b. Deploy Research Agent

Runs `/research-competitor` (6 phases, ~38 minutes):

| Phase | What It Does |
|-------|-------------|
| 1. Competitor Discovery | WebSearch for alternatives in your product category |
| 2. Feature Extraction | WebFetch product pages, extract feature lists |
| 3. Pricing Analysis | Tiers, free plans, enterprise pricing patterns |
| 4. Tech Stack Discovery | Technologies used by competitors |
| 5. Market Sentiment | G2, Capterra, Product Hunt reviews |
| 6. Feature Gap Analysis | What competitors have vs what they're missing |

Output: `docs/competitive-analysis/[slug]-analysis-[date].md` and `.json`

### 1.8c. Extract Top ROI Features

Features ranked by:
- **Competitive coverage** — % of competitors that have it
- **User demand** — mentions in reviews
- **Pricing correlation** — features in paid tiers only
- **Gap opportunities** — missing from all competitors

Categories:

| Category | Criteria | Priority |
|----------|----------|----------|
| **Must-have** | 80%+ competitors have it | Build in MVP |
| **Differentiator** | Only 1-2 competitors have it | Build if feasible |
| **Innovation** | Gap in ALL competitors | High priority |
| **Nice-to-have** | < 50% have it, low demand | Defer to post-MVP |

### 1.8d. Compliance Check

Runs `/compliance-check` on discovered competitors:
- Original naming for shared features (avoid trademarks)
- UX divergence points (don't clone competitor UI)
- Dependency license validation
- Generates DESIGN_ORIGIN.md

### 1.8e. Choose Build Tier

Select your target market:

| Aspect | B2C MVP | Enterprise B2B |
|--------|---------|----------------|
| **Target** | Individual users, small teams | Organizations (10-1000+) |
| **Auth** | Email/OAuth | RBAC + SSO readiness |
| **Billing** | 3 tiers, Stripe Checkout | 4+ tiers, Billing Portal |
| **Tenancy** | Shared workspaces | Row-level isolation |
| **Time to MVP** | ~6 weeks | ~10 weeks |
| **Revenue** | Freemium conversion | Sales-led, higher LTV |

### 1.8f. Auto-Configure Feature Toggles

**B2C MVP:**

| Feature | Setting | Reason |
|---------|---------|--------|
| `multi_tenancy` | false (stub) | Shared workspaces |
| `rbac` | false (stub) | User + Admin only |
| `billing` | true | Simplified: 3 tiers |
| `api_contracts` | false (stub) | Internal API only |
| `route_maps` | false (stub) | Simple SPA routing |
| `compliance` | true | IP compliance only |
| `mobile_packaging` | true | Consumer apps need mobile |

**Enterprise B2B:**

| Feature | Setting | Reason |
|---------|---------|--------|
| `multi_tenancy` | true | Org isolation required |
| `rbac` | true | Full role hierarchy |
| `billing` | true | Full: 4+ tiers |
| `api_contracts` | true | API docs for integrations |
| `route_maps` | true | Security enforcement |
| `compliance` | true | Full SaaS compliance |
| `mobile_packaging` | false | Desktop-first |

### 1.8g-h. Save Config & Set Phase Ordering

Saves `buildTier` config to tech-stack.json with tier-specific roadmap phases.

**B2C MVP phases:**
1. Foundation (auth, DB, core layout)
2. Auth & Onboarding (email/OAuth, welcome flow)
3. Core Features (top ROI from research)
4. Payments (Stripe Checkout, 3 tiers)
5. Growth & Viral (sharing, referrals, notifications)
6. Polish (performance, mobile, SEO)

**Enterprise B2B phases:**
1. Billing Foundation (tenant, RBAC, Stripe, entitlements)
2. Registration & Tenancy (signup, invites, admin)
3. Admin Dashboard (user mgmt, audit logs)
4. Core Features (top ROI from research)
5. API & Integrations (contracts, webhooks, SSO)
6. Compliance & Scale (docs, rate limits, monitoring)

## Build Tier in Orchestration

### `/phase-dev-plan`

Reads `buildTier.roadmap_phase_ordering` from tech-stack.json and uses tier-specific phase templates when generating plans.

### `/create-roadmap`

Uses `buildTier.roadmap_phases` for roadmap structure. Stubbed features generate `CCASP:STUB` placeholder phases.

## Commands

| Command | Description |
|---------|-------------|
| `/competitor-research-build-mode` | Interactive tracker and status dashboard |
| `/competitor-research-build-mode-executor` | Execute individual phases |
| `/research-competitor` | Run 6-phase competitive intelligence standalone |
| `/compliance-check` | Run compliance check on a competitor URL |

## tech-stack.json Schema

```json
{
  "competitorResearch": {
    "enabled": true,
    "run_date": "2026-02-08T00:00:00Z",
    "competitors_analyzed": 5,
    "analysis_path": "docs/competitive-analysis/[slug]-analysis.json",
    "top_features": [
      {
        "name": "Real-time collaboration",
        "category": "must-have",
        "coverage": 0.8,
        "demand_score": 9,
        "tier_correlation": "pro"
      }
    ],
    "innovation_opportunities": [
      {
        "name": "AI-powered suggestions",
        "gap_type": "missing_from_all",
        "estimated_impact": "high"
      }
    ]
  },
  "buildTier": {
    "selected": "b2c_mvp",
    "configured_at": "2026-02-08T00:00:00Z",
    "target_market": "individual_users_small_teams",
    "time_to_mvp_weeks": 6,
    "day_1_revenue_strategy": "freemium_conversion",
    "roadmap_phase_ordering": "b2c_optimized",
    "auto_configured_features": {
      "multi_tenancy": false,
      "rbac": false,
      "api_contracts": false,
      "route_maps": false,
      "mobile_packaging": true
    }
  }
}
```

## Re-enabling Stubbed Features

Features stubbed by B2C MVP can be enabled later:

1. Open nvim-ccasp Project Configuration panel
2. Toggle the feature to ON
3. Re-run `/project-implementation-for-ccasp` (or just the relevant step)
4. Feature generates full config instead of stub

## See Also

- [Phased Development](Phased-Development) — How phase plans work
- [Features](Features) — All CCASP features
- [Neovim Plugin](Neovim-Plugin) — Project Configuration panel
