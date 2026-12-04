# Fynch Plugin for Google Antigravity

Connect **Fynch** to Google Antigravity to bring your live Brand Voice guidelines, technical SEO & AI search (AEO) audits, framework-ready JSON-LD / `llms.txt` fixes, verified sitemap internal links, anti-slop copy grading, and first-party AI crawler analytics directly into your coding agent.

## What's Included

- **Remote MCP Server (`fynch_mcp`)**: Connects to `https://mcp.getfynch.com/mcp` over Streamable HTTP with OAuth 2.1 + PKCE sign-in (or optional `fyn_mcp_...` Bearer tokens for headless CI). Existing Fynch workspaces connect in one click, and new users can start a free trial right inside the sign-in popup.
- **Companion Skill (`fynch`)**: Teaches Antigravity agents how to chain Fynch context resources (`fynch://context/brand-guidelines`, `fynch://context/business-overview`, `fynch://context/seo-strategy`), verified sitemap links (`recommend_verified_links`), WAF/local HTML fallbacks, framework SEO/AEO remediation packages, and 90+ Brand Voice copy grading.

## Capabilities

- **Live SEO, Local Business & AI Search (AEO) Audits**: Score any URL or local HTML template (`audit_url_seo_aeo`), resolve and benchmark US commercial businesses for local search standing, review velocity, competitor complaints, and AI recommendations (`resolve_local_business`, `run_local_rank_audit`), generate Next.js, WordPress, Shopify, or Webflow remediation packages (`get_seo_aeo_fix_package`), check citations in Google AI Overviews and ChatGPT (`check_ai_mentions`), and inspect keyword search volume (`get_keyword_metrics`).
- **Brand Voice & Zero-404 Link Grounding**: Read live Brand Guidelines and ICP specs, ground internal links strictly from your verified sitemap (`recommend_verified_links`), and eliminate AI clichés (`grade_draft_slop`).
- **Buyer Persona Stress-Testing & Content Ideas**: Pressure-test headlines and copy (`stress_test_copy`) and generate trend-grounded content pillars (`generate_grounded_content_ideas`).
- **First-Party & AI Crawler Analytics**: Query up to 90 days of pageviews, conversions, ChatGPT attribution cohorts, and AI crawler hits (`GPTBot`, `ClaudeBot`, `PerplexityBot`) via `query_first_party_analytics`.
- **Shared Workspace Notes & Clean Switching**: Search, read, create, and update versioned briefs, audits, and drafts (`search_notes`, `list_notes`, `get_note`, `create_note`, `update_note`), inspect the active workspace (`get_current_workspace`), and switch OAuth workspaces cleanly via `disconnect_workspace`.

## Scopes & Security

- **Read-Only Access**: Grants 15 diagnostic, local rank audit, context, link-grounding, copy-grading, workspace identity, and analytics tools (plus OAuth session disconnect) and 3 Brand Context resources.
- **Read & Write Access**: Unlocks all 20 tools (adding workspace note creation/updates, buyer persona stress-test reports, opt-in public local audit share links, and queued background site audits).
- **Strict Single-Workspace Isolation & Safe by Design**: Every connection is locked to one workspace at a time to prevent cross-client bleed. Live website publishing, email sending, and ad spend controls are never exposed over MCP. Revoke access anytime in **Fynch Workspace → Settings → Integrations**.

## Local Validation & Marketplace Submission

1. Validate strictly with the Antigravity CLI:
   ```bash
   agy plugin validate --strict ./integrations/antigravity/fynch
   ```
2. Test locally before publishing:
   ```bash
   agy plugin install ./integrations/antigravity/fynch
   ```
3. Publish the contents of `integrations/antigravity/fynch/` to `https://github.com/getfynch/fynch-antigravity-plugin` (updating `"repository"` in `plugin.json` if the GitHub org/repo slug differs) and submit via the **Antigravity Marketplace Partner Interest Form** at https://antigravity.google/docs/plugins.
