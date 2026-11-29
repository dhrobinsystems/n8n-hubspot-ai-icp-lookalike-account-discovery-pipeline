# Sample Output (`SANDBOX_MODE=true`)

Below is a sanitized example execution summary produced by `n8n-hubspot-ai-icp-lookalike-account-discovery-pipeline` running in sandbox mode (`SANDBOX_MODE=true`) against sample data.

```json
{
  "run_id": "run_2026-11-29T08-00-00-000Z",
  "timestamp": "2026-11-29T08:00:04.812Z",
  "sandbox_mode": true,
  "status": "COMPLETED",
  "deals_analyzed": 15,
  "top_ltv_cohort_size": 2,
  "icp_profile": {
    "top_industries": [
      { "value": "computer software", "count": 2 }
    ],
    "median_employees": 145,
    "median_annual_revenue": 21000000,
    "top_countries": [
      { "value": "United States", "count": 2 }
    ],
    "inferred_tech_stack": [
      "HubSpot",
      "Segment",
      "Snowflake"
    ]
  },
  "apollo_candidates_found": 6,
  "exa_candidates_found": 4,
  "source_errors": [],
  "qualified_lookalikes_count": 2,
  "created_count": 0,
  "skipped_existing_count": 1,
  "sandbox_planned_count": 1,
  "failed_count": 0,
  "created_companies": [],
  "skipped_existing": [
    {
      "domain": "zzz_test_existingaccount.example.invalid",
      "existing_hubspot_company_id": "1000000009",
      "lookalike_score": 0.78
    }
  ],
  "sandbox_planned": [
    {
      "domain": "zzz_test_harborcloud.example.invalid",
      "name": "zzz_TEST_HarborCloud Analytics",
      "lookalike_score": 0.85,
      "action": "WOULD_CREATE_HUBSPOT_COMPANY",
      "properties": {
        "name": "zzz_TEST_HarborCloud Analytics",
        "domain": "zzz_test_harborcloud.example.invalid",
        "numberofemployees": 120,
        "country": "United States",
        "icp_lookalike_flag": "true",
        "icp_lookalike_score": "0.85"
      }
    }
  ],
  "failed": [],
  "slack_notified": false,
  "digest_text": "*ICP Lookalike Discovery Run* (`run_2026-11-29T08-00-00-000Z`) - *COMPLETED*\n• Mode: SANDBOX_MODE (no CRM writes, no Slack post)\n• Closed-Won Deals Analyzed: 15 | Top LTV Cohort: 2\n• Top ICP Industries: computer software (2)\n• Qualified Lookalikes: 2 | Created: 0 | Skipped Existing: 1 | Planned (Sandbox): 1 | Failed: 0"
}
```