# AXIS Toolbox — Real-World Hardening Examples

> These were real, unfinished learning and production repos. After **one call to `prepare_for_agentic_purchasing`**, each became fully agent-ready for autonomous purchasing workflows.

**[→ Add AXIS Toolbox to your MCP client](https://smithery.ai/servers/lastmanupinc-hub/axis-toolbox) · [→ For Agents landing page](https://axis-api-6c7z.onrender.com/for-agents) · [→ MCP Registry](https://registry.modelcontextprotocol.io/servers/io.github.lastmanupinc-hub/axis-toolbox)**

---

## Before / After Results

| # | Repo | Type | Before Score | After Score | Key Upgrades | Report |
|---|------|------|:---:|:---:|---|---|
| 1 | [No Fate Payment Engine](#01-no-fate-payment-engine) | Payment API (Node/Stripe/Adyen) | **0/100** | **100/100** ✅ | AP2/UCP compliance, checkout rules, negotiation playbook, MCP config | [View →](examples/01-payment-engine/readiness-score.md) |
| 2 | [No Fate Payment Processing](#02-no-fate-payment-processing) | Fintech App (Node/Stripe) | **0/100** | **100/100** ✅ | Commerce registry, product schema, agent system prompt, self-onboarding | [View →](examples/02-payment-processing/readiness-score.md) |
| 3 | [PMD Product Customizer](#03-pmd-product-customizer) | E-commerce Plugin (WP/JS/PHP) | **0/100** | **100/100** ✅ | Canvas checkout flow, AP2 mandate fields, Visa IC tokenization rules | [View →](examples/03-pmd-customizer/readiness-score.md) |
| 4 | [No Fate Contract](#04-no-fate-contract) | Governance Library (TS/Node) | **0/100** | **100/100** ✅ | Autonomous contract execution playbook, compliance checklist, MCP tools | [View →](examples/04-no-fate-contract/readiness-score.md) |
| 5 | [Diamond Clarity](#05-diamond-clarity) | React Dashboard (React/TS) | **0/100** | **100/100** ✅ | Full purchasing readiness, agent onboarding kit, checkout rules | [View →](examples/05-diamond-clarity/readiness-score.md) |

All examples hardened in **one API call**. All outputs are live artifacts retrieved from the AXIS Toolbox production API.

---

## What AXIS Generates (47 artifacts per repo)

Each `prepare_for_agentic_purchasing` call produces **47 structured files** across 10 programs:

| Program | Key Outputs |
|---------|------------|
| `agentic-purchasing` | `agent-purchasing-playbook.md`, `product-schema.json`, `checkout-flow.md`, `negotiation-rules.md`, `commerce-registry.json` |
| `mcp` | `mcp-config.json`, `connector-map.yaml`, `capability-registry.json`, `server-manifest.yaml` |
| `debug` | `debug-playbook.md`, `incident-template.md`, `tracing-rules.md`, `root-cause-checklist.md` |
| `optimization` | `optimization-rules.md`, `prompt-diff-report.md`, `cost-estimate.json`, `token-budget-plan.md` |
| `search` | `AGENTS.md`, `.cursorrules`, `CLAUDE.md`, `context-map.json`, `repo-profile.yaml` |
| `skills` | `workflow-pack.md`, `policy-pack.md` |
| `brand` | `brand-guidelines.md`, `voice-and-tone.md`, `messaging-system.yaml` |
| `seo` | `seo-rules.md`, `schema-recommendations.json` |
| `superpowers` | `superpower-pack.md`, `workflow-registry.json`, `automation-pipeline.yaml` |
| `marketing` | `campaign-brief.md`, `funnel-map.md` |

Plus **2 synthesized artifacts** (not from generators):
- `mcp_self_onboarding_config.json` — pre-filled MCP config pointing to the AXIS production endpoint
- `agent_system_prompt.md` — copy-paste system prompt for the consuming agent

---

## Example Deep Dives

### 01 — No Fate Payment Engine

**Original state:** Node.js payment API handling Stripe + Adyen. Checkout flow, SCA/3DS2, dispute handling — all implemented. But no AGENTS.md, no AP2 compliance checklist, no negotiation playbook, no MCP config. An agent connecting to this codebase would have no idea how to operate autonomously.

**After hardening:**
- Commerce registry detects both Adyen and Stripe, generates correct mandate fields for each
- AP2 Article 2 + UCP Article 5 + Visa IC compliance checklist fully populated
- SCA/3DS2 handling mapped to AP2 exemption fields
- Dispute/refund flow documented for autonomous agent handling
- Negotiation playbook sets hard limits: Adyen max $5,000/session, Stripe max $50,000/session

```
Snapshot: a6b061c1-e0eb-4b5b-a91e-a3011d29a5c1
GET https://axis-api-6c7z.onrender.com/v1/snapshots/a6b061c1-e0eb-4b5b-a91e-a3011d29a5c1
```

[View full report →](examples/01-payment-engine/readiness-score.md) · [View generated artifacts →](examples/01-payment-engine/after/)

---

### 02 — No Fate Payment Processing

**Original state:** Production fintech app with extensive governance YAML but no agentic commerce infrastructure.

**After hardening:**
- Full product schema with 18 AXIS programs + AP2/UCP/Visa mandate fields
- Commerce registry with bearer auth schema, checkout flow documentation
- Agent system prompt instructs consuming agent on purchase bounds and re-hardening triggers
- mcp_self_onboarding_config.json: one-paste MCP client configuration

```
Snapshot: ce1c9a64-8020-4c93-a45b-7feb9c186318
GET https://axis-api-6c7z.onrender.com/v1/snapshots/ce1c9a64-8020-4c93-a45b-7feb9c186318
```

[View full report →](examples/02-payment-processing/readiness-score.md) · [View generated artifacts →](examples/02-payment-processing/after/)

---

### 03 — PMD Product Customizer

**Original state:** WordPress/WooCommerce canvas-based product customizer (Fabric.js). Full e-commerce checkout in PHP/JS but zero agentic purchasing artifacts.

**After hardening:**
- Canvas checkout flow mapped to AP2 mandate fields for WooCommerce
- Visa Intelligent Commerce tokenization rules generated for the payment flow
- Negotiation rules account for the B2B customization pricing model
- AGENTS.md and .cursorrules generated for the WordPress/PHP tech stack

```
Snapshot: db80241b-694f-42d4-b21a-0bb32f37b966
GET https://axis-api-6c7z.onrender.com/v1/snapshots/db80241b-694f-42d4-b21a-0bb32f37b966
```

[View full report →](examples/03-pmd-customizer/readiness-score.md) · [View generated artifacts →](examples/03-pmd-customizer/after/)

---

### 04 — No Fate Contract

**Original state:** TypeScript governance and contract execution library with detailed governance docs (GPG signing, key succession, refusal patterns). No commerce artifacts whatsoever.

**After hardening:**
- Autonomous contract execution playbook cross-referenced with governance policies
- Compliance checklist validates agent actions against the library's refusal patterns
- MCP config exposes contract governance tools via the Model Context Protocol
- Debug playbook maps to the library's deterministic law engine

```
Snapshot: 15808e57-7309-45f7-81ae-cd20a1067924
GET https://axis-api-6c7z.onrender.com/v1/snapshots/15808e57-7309-45f7-81ae-cd20a1067924
```

[View full report →](examples/04-no-fate-contract/readiness-score.md) · [View generated artifacts →](examples/04-no-fate-contract/after/)

---

### 05 — Diamond Clarity

**Original state:** React/TypeScript governance dashboard with policy enforcement logic. Well-structured but completely missing the agentic commerce layer: no purchasing playbook, no checkout rules, no MCP config.

**After hardening:**
- Full purchasing readiness infrastructure from scratch in one call
- Agent onboarding kit (AGENTS.md + .cursorrules + agent_system_prompt.md) calibrated to the React/TS stack
- Checkout rules and negotiation bounds generated for dashboard-style SaaS pricing
- SEO and brand artifacts for the governance dashboard use case

```
Snapshot: 4a73a853-a1c2-4502-bfc0-8d05ce98d3cc
GET https://axis-api-6c7z.onrender.com/v1/snapshots/4a73a853-a1c2-4502-bfc0-8d05ce98d3cc
```

[View full report →](examples/05-diamond-clarity/readiness-score.md) · [View generated artifacts →](examples/05-diamond-clarity/after/)

---

## How to Harden Your Own Repo

### Option 1 — MCP (Claude, Cursor, any MCP client)

Add AXIS Toolbox to your MCP client:

```json
{
  "mcpServers": {
    "axis-toolbox": {
      "type": "streamable-http",
      "url": "https://axis-api-6c7z.onrender.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_AXIS_API_KEY" }
    }
  }
}
```

Then call:
```
prepare_for_agentic_purchasing
  project_name: "my-project"
  project_type: "web_application"
  frameworks: ["react", "stripe"]
  goals: ["autonomous purchasing", "AP2 compliance"]
  files: [... your source files ...]
```

### Option 2 — REST API

```bash
curl -X POST https://axis-api-6c7z.onrender.com/v1/prepare-for-agentic-purchasing \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "project_name": "my-project",
    "project_type": "web_application",
    "frameworks": ["react", "stripe"],
    "goals": ["agentic commerce", "AP2 compliance"],
    "files": [{"path": "README.md", "content": "..."}],
    "focus": "purchasing"
  }'
```

### Option 3 — Smithery

```bash
npx @smithery/cli@latest add @lastmanupinc-hub/axis-toolbox
```

---

## What Agents Do With This

Agents that call `prepare_for_agentic_purchasing` can immediately:

1. **Research products** — using the product schema and commerce registry
2. **Negotiate** — within bounds defined in `negotiation-rules.md`
3. **Execute purchases** — following `checkout-flow.md` and AP2 mandate fields
4. **Handle disputes** — per the dispute/return flow in `checkout-flow.md`
5. **Verify compliance** — against `ap2-ucp-visa-compliance-checklist.md`
6. **Re-harden on demand** — by calling `prepare_for_agentic_purchasing` again

No additional tools required. The output bundle is designed to be sufficient for full agentic commerce autonomy.

---

## Links

- **MCP endpoint:** `https://axis-api-6c7z.onrender.com/mcp` (Streamable HTTP, 2025-03-26)
- **For Agents page:** `https://axis-api-6c7z.onrender.com/for-agents`
- **MCP Registry:** `io.github.lastmanupinc-hub/axis-toolbox`
- **Smithery:** `smithery.ai/servers/lastmanupinc-hub/axis-toolbox`
- **Capability manifest:** `https://axis-api-6c7z.onrender.com/.well-known/axis.json`
- **Tool discovery:** `https://axis-api-6c7z.onrender.com/.well-known/capabilities.json`

---

---

## A Personal Note

These examples come from my own messy learning repos built over the past year — payment engines I was figuring out, WordPress plugins half-finished, governance libraries that never shipped. None of them were "ready" for anything, let alone autonomous agent purchasing.

I ran each one through `prepare_for_agentic_purchasing` to see what would happen. Every single one went from 0/100 to 100/100 in one call. Not because the original code was secretly good — it wasn't — but because the hardener doesn't judge the code. It generates the missing agentic infrastructure on top of whatever exists.

That's the honest pitch: you don't need a polished codebase to get agent-ready. You need one call.

— Last Man Up

---

**Want this for your own repo? Call `prepare_for_agentic_purchasing` via [AXIS Toolbox](https://smithery.ai/servers/lastmanupinc-hub/axis-toolbox).**

---

## Hosted / commercial

From the same author: [Axis' Iliad](https://iliad.trustfabric.ai) turns any codebase into agent-ready artifacts (AGENTS.md, CLAUDE.md, .cursorrules, MCP configs; 152 generators). Plans: [pricing](https://iliad.trustfabric.ai/pricing) (Free, Starter $29/mo, Pro $99/mo, Growth $299/mo, Enterprise).
