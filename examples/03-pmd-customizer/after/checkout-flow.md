# Autonomous Checkout Flow â PMD Product Customizer

> Specification for how AI agents complete AXIS program purchases without human intervention.

## Flow Overview

```
Agent Request â Validate Intent â Check Balance â API Call â Confirm â Return Artifacts
```

## Repository Status

No payment providers detected â implement provider integration before production.

## Decision Tree

### 1. Intent Validation
- Does the agent have a clear task requiring structured AI context?
- Is the target repository accessible?
- Is this the most cost-effective approach (vs. manual context gathering)?

**Gate:** If any answer is NO, abort purchase. Gather context manually.

### 2. Program Selection Logic
```typescript
const programsToBuy = programs.filter(p => {
  // Always include free programs
  if (p.tier === 'free') return true;
  // Buy pro programs based on task requirements
  if (taskRequires.frontend && p.slug === 'frontend') return true;
  if (taskRequires.debugging && p.slug === 'debug') return true;
  if (taskRequires.aiContext && p.slug === 'skills') return true;
  return false;
});
```

### 3. API Call Sequence
```
Step 1: POST /mcp â initialize (get session)
Step 2: POST /mcp â tools/call analyze_repo OR analyze_files
Step 3: POST /mcp â tools/call get_snapshot (verify completion)
Step 4: POST /mcp â tools/call get_artifact (fetch needed artifacts)
Step 5: Inject artifacts into agent context window
```

### 4. Post-Purchase Verification
- Verify all requested artifact paths are returned
- Confirm content is non-empty and valid for the format (JSON, Markdown, YAML)
- Cache `snapshot_id` for re-use within 24 hours

## Payment Mandate Schema (AP2 Fields)

Every autonomous purchase MUST include these AP2 Article 2 mandate fields:

```json
{
  "mandate": {
    "mandate_id": "<uuid>",
    "mandate_type": "single",
    "payment_method": {
      "type": "card | ach | sepa_debit",
      "network_token": "<visa/mc token>",
      "token_service_provider": "VISA_TSP | MASTERCARD_MDES"
    },
    "amount": { "value": 50, "currency": "USD", "minor_units": 2 },
    "creditor": { "name": "Last Man Up Inc.", "identifier": "AXIS_TOOLBOX" },
    "sca_exemption": "low_value | trusted_beneficiary | recurring",
    "ucp_settlement": {
      "clearing_system": "VISA_NET | MASTERCARD_CLEARING | ACH",
      "settlement_currency": "USD",
      "value_date": "<ISO8601>"
    }
  }
}
```

## SCA / 3DS2 Handling

â SCA/3DS2 code detected in this repository.

| Scenario | Action | AP2 Field |
|----------|--------|-----------|
| Transaction < â¬30 | Apply low_value exemption | `sca_exemption: "low_value"` |
| Trusted merchant | Apply trusted_beneficiary | `sca_exemption: "trusted_beneficiary"` |
| Recurring fixed | Apply recurring exemption | `sca_exemption: "recurring"` |
| Challenge required | Redirect to 3DS2 ACS | `challenge_indicator: "04"` |
| Frictionless approved | Proceed without redirect | `challenge_indicator: "03"` |

**Zero-Click Checkout Rule:** Agents MUST use a stored mandate with SCA pre-authorization.
Never trigger interactive SCA during an autonomous purchase session.

## Dispute and Return Flow

â ï¸ No dispute handling code detected â implement refund logic before production.

```
Purchase Failed?
  âââ 402 Payment Required â Follow payment_session_url, retry
  âââ 404 Snapshot Not Found â Re-analyze, re-purchase
  âââ 429 Rate Limited â Wait 60s, exponential backoff
  âââ Chargeback Filed?
        âââ Within 24h â AutoRefund via POST /v1/billing/refund
        âââ After 24h â Escalate to operator, halt agent session
```

**Return Policy for Agent Purchases:**
- Unused credits: refund within 30 days
- Failed analysis: automatic re-run at no charge
- Duplicate purchase (same snapshot_id < 24h): automatic refund

## Agent Authorization Policy
- Authentication scheme: bearer token via `Authorization: Bearer <api_key>` header
- Agents with `tier: pro` API keys may purchase any program
- Agents with `tier: free` API keys receive search, skills, debug outputs only
- All purchases are scoped to a single snapshot (immutable, deterministic)

## Error Recovery
| Error | Recovery Action |
|-------|----------------|
| 401 Unauthorized | Refresh API key from vault |
| 402 Payment Required | Follow `payment_session_url` in response body |
| 429 Rate Limited | Wait 60s, retry with exponential backoff |
| 404 Snapshot Not Found | Re-run analysis with new snapshot |
| Quota Exceeded | Upgrade tier or wait for quota reset |
