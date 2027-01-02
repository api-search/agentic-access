---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: agentic-receipts-getingeniousai-com-health-api-openapi.yml
  format: yaml
  label: Agentic Receipts (Ingenious AI) Health API
  slug: agentic-receipts-getingeniousai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-receipts-getingeniousai-com/openapi/agentic-receipts-getingeniousai-com-health-api-openapi.yml
- filename: agentic-receipts-getingeniousai-com-receipts-api-openapi.yml
  format: yaml
  label: Agentic Receipts (Ingenious AI) Receipts API
  slug: agentic-receipts-getingeniousai-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-receipts-getingeniousai-com/openapi/agentic-receipts-getingeniousai-com-receipts-api-openapi.yml
- filename: agentic-receipts-getingeniousai-com-usage-api-openapi.yml
  format: yaml
  label: Agentic Receipts (Ingenious AI) Usage API
  slug: agentic-receipts-getingeniousai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-receipts-getingeniousai-com/openapi/agentic-receipts-getingeniousai-com-usage-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Agentic Receipts (Ingenious AI) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Agentic Receipts (Ingenious AI) exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Agentic Receipts (Ingenious AI)
provider_slug: agentic-receipts-getingeniousai-com
slug: agentic-receipts-getingeniousai-com-agentic-access
source_filename: agentic-receipts-getingeniousai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/agentic-receipts-getingeniousai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: apigw_health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/receipts/issue\n  method: post\n  operationId: apigw_issue_receipt_api_v1_receipts_issue_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage\n  method: get\n  operationId: apigw_usage_api_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/receipts\n  method: post\n  operationId: api_create_receipt_api_v1_receipts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/receipts/{rid}\n  method: get\n  operationId: api_get_receipt_api_v1_receipts__rid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/receipts/{rid}/verify\n  method: get\n  operationId: api_verify_receipt_api_v1_receipts__rid__verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/agentic-receipts-getingeniousai-com/agentic-access/agentic-receipts-getingeniousai-com-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Company
- Artificial Intelligence
- Receipts
- Authorization
- Ledger
---
