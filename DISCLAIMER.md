# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-ai-icp-lookalike-account-discovery-pipeline`  
**Author / Provider:** DH Robin · dhRobin Systems

## Educational & Architectural Purpose

Use at your own risk. The workflows, code nodes, configurations, and documentation in this repository are provided for educational and architectural demonstration purposes on an "AS IS" and "AS AVAILABLE" basis, without warranties of any kind, whether express, implied, or statutory, including warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## No Liability

DH Robin and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including data loss, revenue loss, business interruption, CRM corruption, API rate-limit blocks or overages, or unintended notifications—arising out of or in connection with the use, misuse, or deployment of this workflow.

## Automation, CRM & Outbound Risks

CRM enrichment, lookalike discovery, and notification automations carry inherent operational risks. Misconfigured filters, percentile thresholds, score cutoffs, property mappings, or retry intervals can:

* Create inaccurate, incomplete, or duplicate company records in HubSpot.
* Miscalculate Lifetime Value (LTV) rankings or Ideal Customer Profile (ICP) traits.
* Overwrite or trigger unintended downstream CRM workflows, sequences, or routing rules.
* Exhaust API rate limits or monthly search quotas on HubSpot, Apollo, Exa, or Slack.
* Post noisy alerts or cause target accounts to be missed or mis-routed.

Always keep `SANDBOX_MODE=true` during initial testing and validate write behavior in a safe or staging environment before enabling live CRM writes or Slack notifications.

## User Responsibility & Compliance

You are solely responsible for compliance with all applicable laws, regulations, internal policies, and third-party terms of service—including data-protection and privacy rules (such as GDPR, CCPA/CPRA, and CASL), workplace/reporting policies, and the terms of HubSpot, Apollo, Exa, Slack, and n8n.