# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.1.0] - 2026-11-29

### Added

* Importable n8n workflow (`workflow.json`) with weekly Monday schedule (`0 8 * * 1`) and `headerAuth` webhook trigger (`/webhook/icp-lookalike-discovery`).
* Configuration normalization, `$env` access guard, threshold clamping, and fail-fast credential validation (`Normalize & Validate Config`) enforcing `SANDBOX_MODE=true` by default without passing secrets downstream.
* Paginated HubSpot Closed-Won deal search (`hs_is_closed_won` or `CLOSED_WON_STAGE_IDS`), batch deal-to-company association reads, batch company property reads, per-company LTV aggregation, and top-LTV cohort selection (`Fetch HubSpot Closed-Won LTV Cohort`).
* ICP firmographic and technographic trait extraction (`Extract ICP Firmographic & Tech Traits`) with cohort sufficiency gating (`Has Valid LTV Cohort?`).
* Apollo organization search and Exa semantic company search with exponential backoff retries, partial-source failure resilience, seed/noise domain filtering, lookalike scoring, and threshold filtering (`Query Apollo & Exa and Score Lookalikes`).
* Read-only HubSpot domain duplicate checks in all modes, sandbox planning, live idempotent company creation with per-candidate error capture (`Idempotent HubSpot Company Upsert`), insufficient-cohort reporting (`Build Insufficient Cohort Summary`), and conditional Slack digest delivery (`Send Slack Discovery Digest`).
* Repository files including `README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.