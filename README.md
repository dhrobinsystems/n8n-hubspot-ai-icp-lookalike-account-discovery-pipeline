# n8n-hubspot-ai-icp-lookalike-account-discovery-pipeline

An automated n8n workflow that identifies your highest Lifetime Value (LTV) Closed-Won HubSpot accounts, extracts shared firmographic and technographic traits from the top LTV cohort, discovers net-new lookalike companies via Apollo and Exa, checks for existing domains in HubSpot, and safely plans or creates qualified accounts with sandbox gating, exponential retry backoff, and structured run telemetry.

## Table of Contents

* [Why This Design](#why-this-design)
* [Workflow Architecture & Node Reference](#workflow-architecture--node-reference)
* [Prerequisites, HubSpot Scopes & Credentials](#prerequisites-hubspot-scopes--credentials)
* [Setup & Staged Rollout](#setup--staged-rollout)
* [Environment Variables & Runtime Parameters](#environment-variables--runtime-parameters)
* [Data Contracts, Scoring Logic & Output Schema](#data-contracts-scoring-logic--output-schema)
* [Rate Limits, Retries, Failure Modes & Rollback](#rate-limits-retries-failure-modes--rollback)
* [Troubleshooting](#troubleshooting)
* [Repository Structure](#repository-structure)
* [Author](#author)
* [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
* [License](#license)

## Why This Design

Static Ideal Customer Profile (ICP) documents and manual account lists drift away from actual revenue performance over time. This pipeline ties lookalike account discovery directly to realized Closed-Won LTV in HubSpot while protecting CRM data, API quotas, and notification channels through explicit engineering guardrails:

| Design Area | Common Failure in Basic Workflows | How This Workflow Handles It |
| :--- | :--- | :--- |
| **Security & Secret Hygiene** | Passing API keys through node payloads exposes secrets in n8n execution history and downstream item JSON. | `Normalize & Validate Config` checks required keys in `$env` without forwarding them; each downstream Code node reads credentials directly from `$env`. |
| **Safe Sandbox & Write Gate** | Webhook callers or accidental executions write unverified records to HubSpot or post noisy messages to live Slack channels. | `SANDBOX_MODE` defaults to `true`. A webhook request can force sandbox ON (`sandbox_mode: true`), while only `SANDBOX_MODE` in `$env` can switch it OFF. Slack posts only when `sandbox_mode` is `false` and `SLACK_WEBHOOK_URL` is set. |
| **Idempotency & Deduplication** | Re-running a job creates duplicate HubSpot company records or re-surfaces seed accounts and directory sites. | Domains are normalized, seed LTV domains and aggregator/noise domains are filtered out, and a read-only HubSpot company domain `EQ` lookup runs in both sandbox and live modes. |
| **Upstream Resilience** | Rate limits (`429`), transient `5xx` errors, or a single unavailable enrichment provider abort the entire run. | Requests retry with exponential backoff (`RETRY_MAX_ATTEMPTS`, `RETRY_BASE_DELAY_MS`) and `260ms` pacing; if one of Apollo or Exa fails, the error is recorded in `source_errors` and scoring continues on the other source. |
| **Schema & Data Fidelity** | HubSpot enum industries (`COMPUTER_SOFTWARE`), semicolon-separated `web_technologies`, or unvalidated inputs distort matching or cause write errors. | Enum industries are normalized to plain lowercase words for search matching, tech stack tokens are extracted strictly from `web_technologies` without inventing defaults, and free-text industry strings are not written to HubSpot's enum `industry` property. |

## Workflow Architecture & Node Reference

![Workflow Overview](assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[Weekly Monday Discovery Schedule] --+
                                    +--> [Normalize & Validate Config]
[Manual / On-Demand Webhook Trigger] +
                                                   |
                                                   v
                             [Fetch HubSpot Closed-Won LTV Cohort]
                                                   |
                                                   v
                             [Extract ICP Firmographic & Tech Traits]
                                                   |
                                          [Has Valid LTV Cohort?]
                                          /                     \
                                     (true)                     (false)
                                      /                           \
                                     v                             v
             [Query Apollo & Exa and Score Lookalikes]  [Build Insufficient Cohort Summary]
                                     |                             |
                                     v                             |
                      [Idempotent HubSpot Company Upsert]          |
                                     |                             |
                                     +-------------> [Send Slack Discovery Digest] <------------+
```

### Mermaid Flowchart Diagram

```mermaid
flowchart TD
    A["Weekly Monday Discovery Schedule"] --> C["Normalize & Validate Config"]
    B["Manual / On-Demand Webhook Trigger"] --> C
    C --> D["Fetch HubSpot Closed-Won LTV Cohort"]
    D --> E["Extract ICP Firmographic & Tech Traits"]
    E --> F{"Has Valid LTV Cohort?"}
    F -- "Yes" --> G["Query Apollo & Exa and Score Lookalikes"]
    F -- "No" --> H["Build Insufficient Cohort Summary"]
    G --> I["Idempotent HubSpot Company Upsert"]
    I --> J["Send Slack Discovery Digest"]
    H --> J
```

### Node-by-Node Breakdown

1. **`Weekly Monday Discovery Schedule`** (`n8n-nodes-base.scheduleTrigger`)
   - Runs every Monday at `08:00` (`0 8 * * 1`) in your n8n instance's configured timezone.
2. **`Manual / On-Demand Webhook Trigger`** (`n8n-nodes-base.webhook`)
   - Listens on HTTP `POST` `/webhook/icp-lookalike-discovery` protected by `headerAuth` (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`) with `responseMode: "lastNode"`.
3. **`Normalize & Validate Config`** (`n8n-nodes-base.code`)
   - Verifies `$env` access inside Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must allow `$env`).
   - Parses and clamps numeric settings (`top_ltv_percentile`, `min_closed_won_deals`, `max_seed_companies`, `max_lookalike_candidates`, `lookalike_score_threshold`, `retry_max_attempts`, `retry_base_delay_ms`).
   - Enforces `sandbox_mode` (`parseBool(env.SANDBOX_MODE, true) || parseBool(body.sandbox_mode, false)`).
   - Sanitizes `run_id` (`[^\w.-]`, up to 64 characters) and validates required environment variables (`HUBSPOT_ACCESS_TOKEN`, `APOLLO_API_KEY`, `EXA_API_KEY`) without passing secrets downstream.
4. **`Fetch HubSpot Closed-Won LTV Cohort`** (`n8n-nodes-base.code`)
   - Searches `/crm/v3/objects/deals/search` using `dealstage IN CLOSED_WON_STAGE_IDS` if `CLOSED_WON_STAGE_IDS` is set, or `hs_is_closed_won = 'true'` across pipelines otherwise.
   - Paginates up to 50 pages (`limit: 100`, `after` cursor) with `260ms` delay between pages.
   - Returns `insufficient_deals: true` with an empty `top_ltv_cohort` if fewer than `min_closed_won_deals` Closed-Won deals are returned.
   - Reads deal-to-company associations in batches of 100 via `/crm/v4/associations/deals/companies/batch/read`, then batch-reads company properties (`name`, `domain`, `industry`, `numberofemployees`, `annualrevenue`, `country`, `web_technologies`) in batches of 100 via `/crm/v3/objects/companies/batch/read`.
   - Aggregates deal `amount` per company, filters to companies with a normalized non-empty `domain`, sorts descending by `total_ltv`, and slices the top `Math.max(1, Math.min(max_seed_companies, Math.ceil(rankedCompanies.length * top_ltv_percentile)))` accounts into `top_ltv_cohort`.
5. **`Extract ICP Firmographic & Tech Traits`** (`n8n-nodes-base.code`)
   - Sets `has_valid_cohort: false` with empty `icp_profile` values if `insufficient_deals` is true or `top_ltv_cohort` is empty.
   - Computes `top_industries` (top 3, excluding empty/`unknown`), `top_countries` (top 3, excluding empty/`unknown`), `median_employees` (median of positive employee counts), `median_annual_revenue` (median of positive annual revenue values), and `inferred_tech_stack` (top 6 semicolon-separated tokens from `web_technologies` across the cohort).
   - Strips raw `web_technologies` from each item in `top_ltv_cohort` before passing data downstream.
6. **`Has Valid LTV Cohort?`** (`n8n-nodes-base.if`)
   - Routes `true` items to `Query Apollo & Exa and Score Lookalikes` and `false` items to `Build Insufficient Cohort Summary`.
7. **`Query Apollo & Exa and Score Lookalikes`** (`n8n-nodes-base.code`)
   - Queries Apollo (`/api/v1/mixed_companies/search`) with top industry keyword tags, target locations, employee range (`[max(10, round(medianEmp * 0.5)), max(empMin + 25, round(medianEmp * 2))]`), and page size up to `min(50, max_lookalike_candidates * 2)`.
   - Queries Exa (`/search`) using a natural query built from the top industry, up to 3 inferred tech stack items, and median employee count (`numResults: min(25, max_lookalike_candidates)`, `type: "neural"`, `category: "company"`).
   - Appends per-source errors to `source_errors`; throws an error if both Apollo and Exa fail (`sourceErrors.length === 2`).
   - Excludes blank domains, seed cohort domains, and aggregator/noise domains (`linkedin.com`, `crunchbase.com`, `g2.com`, `capterra.com`, `wikipedia.org`, `github.com`, `zoominfo.com`, social/media/job/data sites), computes `lookalike_score` (`0.0` to `0.99`), filters by `lookalike_score_threshold`, sorts descending by `lookalike_score`, and caps at `max_lookalike_candidates`.
8. **`Idempotent HubSpot Company Upsert`** (`n8n-nodes-base.code`)
   - Runs a read-only `/crm/v3/objects/companies/search` (`domain EQ <cand.domain>`) with `260ms` pacing for each candidate in both sandbox and live modes.
   - Records existing matches in `skipped_existing`.
   - Builds `properties` (`name`, `domain`, `icp_lookalike_flag: "true"`, `icp_lookalike_score: String(cand.lookalike_score)`, plus `numberofemployees` when `> 0` and `country` when present and not `"Unknown"`).
   - Appends planned records to `sandbox_planned` without creating HubSpot records when `sandbox_mode` is `true`.
   - Calls `/crm/v3/objects/companies` (`POST`) and appends created records to `created_companies` when `sandbox_mode` is `false`.
   - Captures per-candidate errors in `failed` (up to 10 items) and sets `status` to `"COMPLETED_WITH_ERRORS"` when `failed.length > 0` (otherwise `"COMPLETED"`).
9. **`Build Insufficient Cohort Summary`** (`n8n-nodes-base.code`)
   - Emits a structured `"SKIPPED_INSUFFICIENT_COHORT"` summary object when the cohort check is false.
10. **`Send Slack Discovery Digest`** (`n8n-nodes-base.code`)
    - Builds `digest_text` and posts `{ text: digestText }` to `SLACK_WEBHOOK_URL` only when `SLACK_WEBHOOK_URL` is set and `sandbox_mode` is `false`. Sets `slack_notified: true` when posted, `false` otherwise.

## Prerequisites, HubSpot Scopes & Credentials

### HubSpot Private App Scopes

* `crm.objects.deals.read` — Search and read Closed-Won deals (`dealname`, `amount`, `closedate`, `hs_object_id`, `hs_is_closed_won`, `dealstage`).
* `crm.objects.companies.read` — Batch-read company firmographics (`name`, `domain`, `industry`, `numberofemployees`, `annualrevenue`, `country`, `web_technologies`) and check existing company domains.
* `crm.objects.companies.write` — Create net-new company records when `SANDBOX_MODE=false`.
* **Recommended Custom Company Properties** (create before enabling live writes):
  * `icp_lookalike_flag` (Single-line text or enumeration/boolean-compatible property)
  * `icp_lookalike_score` (Number or single-line text property)

### Credentials & Environment Secrets

* `HUBSPOT_ACCESS_TOKEN` — HubSpot Private App bearer token (`pat-...`).
* `APOLLO_API_KEY` — Apollo API key sent via `x-api-key`.
* `EXA_API_KEY` — Exa API key sent via `x-api-key`.
* `SLACK_WEBHOOK_URL` — Optional Slack Incoming Webhook URL (`https://hooks.slack.com/services/...`), used only when `SANDBOX_MODE=false`.
* `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL` — n8n `Header Auth` credential attached to `Manual / On-Demand Webhook Trigger`.

### n8n Instance Settings

* `$env` must be accessible inside Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must not block `$env`).
* Outbound HTTPS access from the n8n runtime to `api.hubapi.com`, `api.apollo.io`, `api.exa.ai`, and (when live Slack alerts are enabled) `hooks.slack.com`.

## Setup & Staged Rollout

### Step 1: Configure Environment Variables & HubSpot Properties

1. Configure your n8n environment variables from `.env.example` with `SANDBOX_MODE=true`.
2. Ensure `HUBSPOT_ACCESS_TOKEN`, `APOLLO_API_KEY`, and `EXA_API_KEY` are populated.
3. In HubSpot, create the custom Company properties `icp_lookalike_flag` and `icp_lookalike_score` before enabling live writes.

### Step 2: Import & Wire Credentials in n8n

1. Import `workflow.json` into n8n (`Workflows` -> `Import from File` or paste JSON).
2. Open `Manual / On-Demand Webhook Trigger` and select your `Header Auth` credential in place of `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`.
3. Keep the workflow inactive (`active: false`) and `SANDBOX_MODE=true` during initial testing.

### Step 3: Run a Sandbox Webhook Smoke Test

```bash
curl -X POST "https://your-n8n-host.example/webhook/icp-lookalike-discovery" \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Auth: your-header-auth-secret" \
  -d '{
    "run_id": "smoke_sandbox_01",
    "sandbox_mode": true,
    "min_closed_won_deals": 1,
    "top_ltv_percentile": 0.25,
    "lookalike_score_threshold": 0.60
  }'
```

Verify in the response JSON:

* `sandbox_mode` is `true`
* `created_count` is `0` and `slack_notified` is `false`
* `sandbox_planned` lists candidate accounts and properties that would be created
* `skipped_existing` reflects real domain matches already present in HubSpot

### Step 4: Live Verification & Weekly Schedule Activation

1. Set `SANDBOX_MODE=false` in `$env` and set `MAX_LOOKALIKES=2` for an initial controlled live test.
2. Trigger a test run, confirm the created Company record(s) in HubSpot, and verify `slack_notified: true` if `SLACK_WEBHOOK_URL` is configured.
3. Re-run with the same inputs and verify existing domains appear in `skipped_existing` without creating duplicates.
4. Restore production thresholds (`MIN_CLOSED_WON_DEALS=3`, `TOP_LTV_PERCENTILE=0.20`, `MAX_LOOKALIKES=20`, `LOOKALIKE_SCORE_THRESHOLD=0.65`) and activate the workflow for the Monday `08:00` schedule.

## Environment Variables & Runtime Parameters

| Name | Where Read | Default | Clamped / Valid Values | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `HUBSPOT_ACCESS_TOKEN` | `$env` | `""` (required) | Non-empty string | Bearer token for HubSpot CRM search, association batch read, company batch read, and company create. |
| `APOLLO_API_KEY` | `$env` | `""` (required) | Non-empty string | `x-api-key` for `/api/v1/mixed_companies/search`. |
| `EXA_API_KEY` | `$env` | `""` (required) | Non-empty string | `x-api-key` for `/search`. |
| `SLACK_WEBHOOK_URL` | `$env` | `""` (optional) | Valid webhook URL | Target URL for Slack digest when `sandbox_mode` is `false`. |
| `CLOSED_WON_STAGE_IDS` | `$env` | `""` (optional) | Comma-separated IDs | Uses `dealstage IN [...]` when set; otherwise filters by `hs_is_closed_won = 'true'`. |
| `SANDBOX_MODE` / `sandbox_mode` | `$env` / webhook body | `true` | Boolean (`true`/`false`) | `SANDBOX_MODE` defaults to `true`; webhook body can only force `true`, never override `SANDBOX_MODE=true` in `$env` to `false`. |
| `run_id` | webhook body | Generated ISO run ID | Alphanumeric, `_`, `.`, `-` (max 64 chars) | Run identifier included in output and Slack digest. |
| `TOP_LTV_PERCENTILE` / `top_ltv_percentile` | `$env` / webhook body | `0.20` | `0.05` to `0.50` | Share of ranked LTV companies selected as ICP seeds. |
| `MIN_CLOSED_WON_DEALS` / `min_closed_won_deals` | `$env` / webhook body | `3` | `1` to `500` | Minimum Closed-Won deals required to proceed past LTV cohort fetch. |
| `MAX_SEED_COMPANIES` / `max_seed_companies` | `$env` / webhook body | `25` | `1` to `100` | Upper bound on seed companies in `top_ltv_cohort`. |
| `MAX_LOOKALIKES` / `max_lookalike_candidates` | `$env` / webhook body | `20` | `1` to `100` | Maximum scored lookalike accounts kept in `lookalike_candidates`. |
| `LOOKALIKE_SCORE_THRESHOLD` / `lookalike_score_threshold` | `$env` / webhook body | `0.65` | `0.10` to `0.99` | Minimum `lookalike_score` required for a candidate to qualify. |
| `RETRY_MAX_ATTEMPTS` / `retry_max_attempts` | `$env` / webhook body | `3` | `1` to `8` | Retry count on HTTP `429`, `5xx`, or network error (`0`). |
| `RETRY_BASE_DELAY_MS` / `retry_base_delay_ms` | `$env` / webhook body | `1500` | `250` to `15000` (ms) | Base delay for exponential backoff (`base * 2^(attempt - 1)`). |

## Data Contracts, Scoring Logic & Output Schema

### Candidate Scoring Rules

* **Apollo candidates** combine industry fit (`0.35` if in `top_industries`, `0.20` if blank/unknown, `0.15` otherwise), employee range fit (`0.30` if inside `[empMin, empMax]`, `0.15` otherwise), country fit (`0.20` if in `top_countries`, `0.10` otherwise), and source presence (`0.10`), capped at `0.99`.
* **Exa candidates** start at `0.55` when `inferred_tech_stack` has items (plus `0.08` per matched tech token in snippet text, capped at `0.95`) or `0.66` when `inferred_tech_stack` is empty.
* **Overlap boost:** When a domain appears in both Apollo and Exa, `sources` and `signals` are merged and `lookalike_score` becomes `min(0.99, max(existing, semanticScore) + 0.05)`.

### Final Output Object

```json
{
  "run_id": "run_2026-11-29T08-00-00-000Z",
  "timestamp": "2026-11-29T08:00:05.120Z",
  "sandbox_mode": true,
  "status": "COMPLETED",
  "deals_analyzed": 48,
  "top_ltv_cohort_size": 6,
  "icp_profile": {
    "top_industries": [
      { "value": "computer software", "count": 4 }
    ],
    "median_employees": 135,
    "median_annual_revenue": 18500000,
    "top_countries": [
      { "value": "United States", "count": 5 }
    ],
    "inferred_tech_stack": [
      "HubSpot",
      "Segment",
      "Snowflake"
    ]
  },
  "apollo_candidates_found": 18,
  "exa_candidates_found": 12,
  "source_errors": [],
  "qualified_lookalikes_count": 5,
  "created_count": 0,
  "skipped_existing_count": 1,
  "sandbox_planned_count": 4,
  "failed_count": 0,
  "created_companies": [],
  "skipped_existing": [
    {
      "domain": "existingaccount.example.invalid",
      "existing_hubspot_company_id": "1000000001",
      "lookalike_score": 0.78
    }
  ],
  "sandbox_planned": [],
  "failed": [],
  "slack_notified": false,
  "digest_text": "*ICP Lookalike Discovery Run* (`run_2026-11-29T08-00-00-000Z`) - *COMPLETED*\n• Mode: SANDBOX_MODE (no CRM writes, no Slack post)\n• Closed-Won Deals Analyzed: 48 | Top LTV Cohort: 6\n• Top ICP Industries: computer software (4)\n• Qualified Lookalikes: 5 | Created: 0 | Skipped Existing: 1 | Planned (Sandbox): 4 | Failed: 0"
}
```

## Rate Limits, Retries, Failure Modes & Rollback

* **Retries & Pacing:** `postJson` retries HTTP `429`, HTTP `5xx`, and status `0` up to `retry_max_attempts` using `retry_base_delay_ms * 2^(attempt - 1)`. Deal pagination pages and per-candidate HubSpot domain searches pause for `260ms` between calls.
* **Partial vs. Full Discovery Failure:** If one of Apollo or Exa fails and the other succeeds, `source_errors` records the failure and scoring continues on available results. If both fail, the node throws an error.
* **Per-Record Write Failures:** Errors during HubSpot domain lookup or company creation for a single candidate are added to `failed` (up to 10 entries) and set `status` to `"COMPLETED_WITH_ERRORS"` without aborting the remaining candidates.
* **Insufficient Data Gate:** Runs with fewer than `min_closed_won_deals` Closed-Won deals or zero associated companies with valid domains exit via `Build Insufficient Cohort Summary` with `status: "SKIPPED_INSUFFICIENT_COHORT"`.
* **Rollback Procedure:** If unintended companies are created during a live run (`SANDBOX_MODE=false`), inspect `created_companies` in the run output and delete or archive those company IDs in HubSpot.

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Error mentioning `N8N_BLOCK_ENV_ACCESS_IN_NODE` | Code node access to `$env` is blocked on the n8n instance. | Enable `$env` access in Code nodes on your n8n instance and restart n8n. |
| Error listing missing environment variables | One or more of `HUBSPOT_ACCESS_TOKEN`, `APOLLO_API_KEY`, or `EXA_API_KEY` is empty or unset. | Set all three required environment variables in the n8n runtime environment. |
| Webhook call is rejected (`401` / `403`) | Missing or mismatched header auth credential on `Manual / On-Demand Webhook Trigger`. | Attach a valid `Header Auth` credential to the webhook node and include the matching header in your request. |
| `sandbox_mode` stays `true` despite `"sandbox_mode": false` in body | `SANDBOX_MODE` is `true` in `$env` (or unset, defaulting to `true`). | Set `SANDBOX_MODE=false` in `$env` to allow live writes. |
| `status` is `"SKIPPED_INSUFFICIENT_COHORT"` | Fewer Closed-Won deals than `MIN_CLOSED_WON_DEALS`, custom deal stages not listed in `CLOSED_WON_STAGE_IDS`, or associated companies lack `domain`. | Set `CLOSED_WON_STAGE_IDS` if using custom pipelines, add domains to associated HubSpot companies, or lower `MIN_CLOSED_WON_DEALS` during testing. |
| `failed_count` > `0` in live mode | Missing `icp_lookalike_flag` or `icp_lookalike_score` properties, or missing `crm.objects.companies.write` scope. | Create both custom Company properties in HubSpot, grant `crm.objects.companies.write`, and inspect `failed` details. |

## Repository Structure

```text
n8n-hubspot-ai-icp-lookalike-account-discovery-pipeline/
├── workflow.json          # n8n workflow definition (triggers, config, LTV cohort, ICP traits, Apollo/Exa scoring, upsert, Slack digest)
├── README.md              # Architecture, setup, configuration, output schema, troubleshooting, and operational guide
├── DISCLAIMER.md          # Liability limitation and CRM automation risk notice
├── LICENSE                # MIT License
├── CHANGELOG.md           # Release history
├── .env.example           # Environment variable template
├── .gitignore             # Ignored secret, output, and local editor files
└── examples/
    └── sample-output.md   # Sanitized sandbox execution output example
```

## Author

**DH Robin** — Revenue Infrastructure Architect | HubSpot CRM Architecture | RevOps Automation | Outbound Systems · Solo Architect at **dhRobin Systems**  
* Website: https://dhrobinsystems.com
* GitHub: https://github.com/dhrobinsystems
* LinkedIn: https://linkedin.com/in/dhrobin
* Portfolio: https://behance.net/dhrobinsystems
* Email: robin@dhrobinsystems.com

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-ai-icp-lookalike-account-discovery-pipeline`) are for educational and architectural demonstration purposes.

* **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
* **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
* **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
