---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 10
api_specs:
- filename: lobstr-io-accounts-api-openapi.yml
  format: yaml
  label: lobstr.io Accounts API
  slug: lobstr-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-accounts-api-openapi.yml
- filename: lobstr-io-balance-api-openapi.yml
  format: yaml
  label: lobstr.io Balance API
  slug: lobstr-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-balance-api-openapi.yml
- filename: lobstr-io-catalog-api-openapi.yml
  format: yaml
  label: lobstr.io Catalog API
  slug: lobstr-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-catalog-api-openapi.yml
- filename: lobstr-io-feedback-api-openapi.yml
  format: yaml
  label: lobstr.io Feedback API
  slug: lobstr-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-feedback-api-openapi.yml
- filename: lobstr-io-oauth-api-openapi.yml
  format: yaml
  label: lobstr.io OAuth API
  slug: lobstr-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-oauth-api-openapi.yml
- filename: lobstr-io-run-api-openapi.yml
  format: yaml
  label: lobstr.io Run API
  slug: lobstr-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-run-api-openapi.yml
- filename: lobstr-io-runs-api-openapi.yml
  format: yaml
  label: lobstr.io Runs API
  slug: lobstr-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-runs-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: lobstr.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/oauth/grants/{grant_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/feedback
operation_count: 15
overview: 'lobstr.io exposes 15 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 3 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: lobstr.io
provider_slug: lobstr-io
slug: lobstr-io-agentic-access
source_filename: lobstr-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: generated\nsource: openapi/lobstr-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 5\n    connected: 10\n  by_consequence:\n    write: 3\n    read: 10\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v2/run\n  method: post\n  operationId: run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/catalog\n  method: get\n  operationId: catalog\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/catalog/{source}/{resource}/{verb}\n  method: get\n  operationId: operation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/catalog/{source}/{resource}/{verb}/status\n  method: get\n  operationId: operation_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/balance\n  method: get\n  operationId: balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/feedback\n  method: post\n  operationId: send_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts\n  method: post\n  operationId: connect_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/accounts\n  method: get\n  operationId: list_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/accounts/{account_id}\n\
  \  method: delete\n  operationId: delete_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/oauth/grants\n  method: get\n  operationId: list_connected_apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/oauth/grants/{grant_id}\n  method: delete\n  operationId: revoke_connected_app\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/runs\n  method: get\n  operationId:\
  \ list_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/runs/{run_id}\n  method: get\n  operationId: get_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/runs/{run_id}/response\n  method: get\n  operationId: get_run_response\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lobstr-io/agentic-access/lobstr-io-agentic-access.yml
summary_line: 15 operations · 5 acting · 1 human-in-the-loop
tags:
- Data Extraction
- Web Scraping
- AI Integration
- JSON:API
- MCP
---
