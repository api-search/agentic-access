---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: kugu-ai-billing-api-openapi.yml
  format: yaml
  label: Kugu Billing API
  slug: kugu-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-billing-api-openapi.yml
- filename: kugu-ai-generations-api-openapi.yml
  format: yaml
  label: Kugu Generations API
  slug: kugu-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-generations-api-openapi.yml
- filename: kugu-ai-health-api-openapi.yml
  format: yaml
  label: Kugu Health API
  slug: kugu-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-health-api-openapi.yml
- filename: kugu-ai-keys-api-openapi.yml
  format: yaml
  label: Kugu Keys API
  slug: kugu-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-keys-api-openapi.yml
- filename: kugu-ai-usage-api-openapi.yml
  format: yaml
  label: Kugu Usage API
  slug: kugu-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-usage-api-openapi.yml
- filename: kugu-ai-well-known-api-openapi.yml
  format: yaml
  label: Kugu .well Known API
  slug: kugu-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Kugu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/checkout
operation_count: 16
overview: 'Kugu exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 4 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kugu
provider_slug: kugu-ai
slug: kugu-ai-agentic-access
source_filename: kugu-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/kugu-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 10\n    acting: 6\n  by_consequence:\n    read: 10\n    physical: 1\n    write: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauthMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: resourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing\n  method: get\n  operationId: billing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/checkout\n  method: post\n  operationId: billingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/auto-topup\n  method: get\n  operationId: getAutoTopUp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/auto-topup\n  method: patch\n  operationId: updateAutoTopUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/auto-topup/setup\n  method: post\n  operationId: setupAutoTopUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/generations\n  method: get\n  operationId: listGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/generations\n  method: post\n  operationId: generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generations/{id}\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/generations/{id}/images/{index}.png\n  method: get\n  operationId: image\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/{id}\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kugu-ai/agentic-access/kugu-ai-agentic-access.yml
summary_line: 16 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- App Store
- Screenshots
- App Store Optimization
- Mobile App
- Image Generation
- Design
- MCP
- Artificial Intelligence
---
