---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: placefeed-io-account-api-openapi.yml
  format: yaml
  label: Placefeed Account API
  slug: placefeed-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-account-api-openapi.yml
- filename: placefeed-io-billing-api-openapi.yml
  format: yaml
  label: Placefeed Billing API
  slug: placefeed-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-billing-api-openapi.yml
- filename: placefeed-io-jobs-api-openapi.yml
  format: yaml
  label: Placefeed Jobs API
  slug: placefeed-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-jobs-api-openapi.yml
- filename: placefeed-io-places-api-openapi.yml
  format: yaml
  label: Placefeed Places API
  slug: placefeed-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-places-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Placefeed Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/account/rotate-key
operation_count: 8
overview: 'Placefeed exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 2 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Placefeed
provider_slug: placefeed-io
slug: placefeed-io-agentic-access
source_filename: placefeed-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/placefeed-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    safety-critical: 1\n    write: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/account\n  method: get\n  operationId: account_v1_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/rotate-key\n  method: post\n  operationId: rotate_key_v1_account_rotate_key_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search_v1_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrich\n  method: post\n  operationId: enrich_v1_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: post\n  operationId: create_job_v1_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/results\n  method: get\n  operationId: job_results_v1_jobs__job_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/prices\n  method: get\n  operationId: prices_v1_billing_prices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/placefeed-io/agentic-access/placefeed-io-agentic-access.yml
summary_line: 8 operations · 3 acting · 1 human-in-the-loop
tags:
- Company
- Local Business Data
- Places
- Lead Generation
- Business Listings
- MCP
- Geolocation
---
