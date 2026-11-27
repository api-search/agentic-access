---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 15
api_specs:
- filename: chikocorp-com-batch-api-openapi.yml
  format: yaml
  label: ChikoCorp Batch API
  slug: chikocorp-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-batch-api-openapi.yml
- filename: chikocorp-com-batches-api-openapi.yml
  format: yaml
  label: ChikoCorp Batches API
  slug: chikocorp-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-batches-api-openapi.yml
- filename: chikocorp-com-cases-api-openapi.yml
  format: yaml
  label: ChikoCorp Cases API
  slug: chikocorp-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-cases-api-openapi.yml
- filename: chikocorp-com-credits-api-openapi.yml
  format: yaml
  label: ChikoCorp Credits API
  slug: chikocorp-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-credits-api-openapi.yml
- filename: chikocorp-com-preflight-api-openapi.yml
  format: yaml
  label: ChikoCorp Preflight API
  slug: chikocorp-com-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-preflight-api-openapi.yml
- filename: chikocorp-com-reports-api-openapi.yml
  format: yaml
  label: ChikoCorp Reports API
  slug: chikocorp-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-reports-api-openapi.yml
- filename: chikocorp-com-screen-api-openapi.yml
  format: yaml
  label: ChikoCorp Screen API
  slug: chikocorp-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-screen-api-openapi.yml
- filename: chikocorp-com-verification-api-openapi.yml
  format: yaml
  label: ChikoCorp Verification API
  slug: chikocorp-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-verification-api-openapi.yml
- filename: chikocorp-com-watchlist-api-openapi.yml
  format: yaml
  label: ChikoCorp Watchlist API
  slug: chikocorp-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-watchlist-api-openapi.yml
- filename: chikocorp-com-webhooks-api-openapi.yml
  format: yaml
  label: ChikoCorp Webhooks API
  slug: chikocorp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-webhooks-api-openapi.yml
- filename: chikocorp-com-x402-api-openapi.yml
  format: yaml
  label: ChikoCorp X402 API
  slug: chikocorp-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-x402-api-openapi.yml
consequence_counts:
  physical: 5
  read: 15
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ChikoCorp Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/verification/monitors/{id}/pause
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/preflight/inspect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/verification/monitors/{id}/resume
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402/preflight/remediation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/x402/screen
operation_count: 33
overview: 'ChikoCorp exposes 33 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 12 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChikoCorp
provider_slug: chikocorp-com
slug: chikocorp-com-agentic-access
source_filename: chikocorp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/chikocorp-com-tron-usdt-risk-openapi.yml, openapi/chikocorp-com-x402-launch-verification-openapi.yml,\n  openapi/chikocorp-com-x402-preflight-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 15\n    acting: 18\n  by_consequence:\n    read: 15\n    write: 12\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/credits/availability\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/search\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/{id}/reports\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/batch/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/batch/{id}/process\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/watchlist\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screen\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/screen\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watchlist\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/test\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/verification/availability\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verification/quotes\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/verification/cases\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/verification/cases/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verification/cases/{id}/result\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verification/cases/{id}/report.md\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verification/cases/{id}/retest\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/verification/monitors\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/verification/monitors/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verification/monitors/{id}/pause\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/verification/monitors/{id}/resume\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/verification/monitors/{id}/credits\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preflight/inspect\n  method: post\n  operationId: inspect_x402_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/preflight/audit\n  method: get\n  operationId: audit_x402_endpoint_query\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/preflight/audit\n  method: post\n  operationId: audit_x402_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/preflight/remediation\n  method: post\n  operationId: order_x402_remediation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/chikocorp-com/agentic-access/chikocorp-com-agentic-access.yml
summary_line: 33 operations · 18 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Cryptocurrency
- x402
- Payments
- Stablecoins
- TRON
- Risk Screening
- Developer Tools
- Diagnostics
---
