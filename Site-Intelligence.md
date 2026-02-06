# Website Intelligence System (Site-Intel)

A 5-layer analysis engine that crawls, summarizes, maps, remembers, and judges websites. Available as both a CLI command and an MCP server for use within Claude Code.

## Quick Start

```bash
# CLI usage
ccasp site-intel scan https://example.com
ccasp site-intel summarize https://example.com
ccasp site-intel graph https://example.com
ccasp site-intel recommend https://example.com

# Web dashboard
ccasp site-intel dashboard
# Opens http://localhost:3848
```

## The 5 Layers

### Layer 1: Discovery
Crawls target URLs and collects raw data:
- **Page crawler** with depth control and rate limiting
- **Route parser** for SPA and server-rendered apps
- **Accessibility auditing** (WCAG compliance checks)
- **Lighthouse integration** for performance metrics

### Layer 2: Summarizer
AI-powered content analysis:
- Page structure analysis (headings, sections, navigation)
- Content extraction and summarization
- Technology detection (frameworks, CDNs, analytics)
- SEO metadata analysis

### Layer 3: Graph
Builds site structure maps:
- Internal/external link graph
- Navigation hierarchy
- Page relationship mapping
- Orphan page detection
- Visualization output

### Layer 4: Memory
Persistent knowledge store:
- ChromaDB-backed vector storage
- Tracks changes between scans (drift detection)
- Stores historical analysis for comparison
- Query past scans semantically

### Layer 5: Judgment
Recommendation engine:
- Scoring based on performance, accessibility, SEO
- Prioritized improvement suggestions
- Competitive comparison support
- Export-ready reports

## MCP Server

Site-Intel runs as an MCP server, making all 5 layers available to Claude Code:

```json
// .mcp.json
{
  "mcpServers": {
    "site-intel": {
      "command": "node",
      "args": ["src/site-intel/mcp-server.js"],
      "description": "Website Intelligence System"
    }
  }
}
```

### Available MCP Tools

| Tool | Description |
|------|-------------|
| `site_intel_scan` | Crawl a URL and collect data |
| `site_intel_summarize` | Analyze page content with AI |
| `site_intel_graph` | Build site structure map |
| `site_intel_recommend` | Get improvement recommendations |
| `site_intel_page` | Get detailed page analysis |
| `site_intel_drift` | Compare current vs previous scan |
| `site_intel_status` | Check scan status and history |

## Web Dashboard

The built-in dashboard at `http://localhost:3848` provides:
- Real-time scan progress
- Interactive site graph visualization
- Page-by-page analysis results
- Historical comparison charts
- Export to PDF/JSON

## Configuration

Site-Intel uses your project's tech stack detection to customize analysis:
- React apps get SPA-specific route parsing
- Server-rendered apps get SSR-specific checks
- API endpoints get response time monitoring
