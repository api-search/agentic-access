---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: tnt-audit-com-signup-api-openapi.yml
  format: yaml
  label: TNT House Signup API
  slug: tnt-audit-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-signup-api-openapi.yml
- filename: tnt-audit-com-token-risk-api-openapi.yml
  format: yaml
  label: TNT House Token Risk API
  slug: tnt-audit-com-token-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-token-risk-api-openapi.yml
- filename: tnt-audit-com-trial-api-openapi.yml
  format: yaml
  label: TNT House Trial API
  slug: tnt-audit-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-trial-api-openapi.yml
- filename: tnt-audit-com-webhooks-api-openapi.yml
  format: yaml
  label: TNT House Webhooks API
  slug: tnt-audit-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-webhooks-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: TNT House Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/webhooks/subscribe
operation_count: 8
overview: 'TNT House exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 2 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TNT House
provider_slug: tnt-audit-com
slug: tnt-audit-com-agentic-access
source_filename: tnt-audit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tnt-audit-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    write: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/token-risk\n  method: get\n  operationId: getTokenRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/token-risk/x402\n  method: get\n  operationId: getTokenRiskX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/token-risk/batch\n  method: post\n  operationId: getTokenRiskBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/token-risk/history\n  method: get\n  operationId: getTokenRiskHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/subscribe\n  method: post\n  operationId: createWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  - path: /api/v1/webhooks/subscribe\n  method: get\n  operationId: listWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/signup\n  method: post\n  operationId: signup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trial/check\n  method: post\n  operationId: trialCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tnt-audit-com/agentic-access/tnt-audit-com-agentic-access.yml
summary_line: 8 operations · 3 acting · 1 human-in-the-loop
tags:
- AI Audits
- Token Audits
- Solana
- DAO
---
