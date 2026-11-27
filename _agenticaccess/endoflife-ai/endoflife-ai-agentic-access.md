---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 13
api_specs:
- filename: endoflife-ai-alerts-api-openapi.yml
  format: yaml
  label: endoflife.ai Alerts API
  slug: endoflife-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-alerts-api-openapi.yml
- filename: endoflife-ai-badge-api-openapi.yml
  format: yaml
  label: endoflife.ai Badge API
  slug: endoflife-ai-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-badge-api-openapi.yml
- filename: endoflife-ai-batch-api-openapi.yml
  format: yaml
  label: endoflife.ai Batch API
  slug: endoflife-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-batch-api-openapi.yml
- filename: endoflife-ai-endoflife-ai-api-api-openapi.yml
  format: yaml
  label: endoflife.ai Endoflife.ai API
  slug: endoflife-ai-endoflife-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-endoflife-ai-api-api-openapi.yml
- filename: endoflife-ai-keys-api-openapi.yml
  format: yaml
  label: endoflife.ai Keys API
  slug: endoflife-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-keys-api-openapi.yml
- filename: endoflife-ai-metrics-api-openapi.yml
  format: yaml
  label: endoflife.ai Metrics API
  slug: endoflife-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-metrics-api-openapi.yml
- filename: endoflife-ai-openapi-json-api-openapi.yml
  format: yaml
  label: endoflife.ai Openapi.json API
  slug: endoflife-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-openapi-json-api-openapi.yml
- filename: endoflife-ai-product-api-openapi.yml
  format: yaml
  label: endoflife.ai Product API
  slug: endoflife-ai-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-product-api-openapi.yml
- filename: endoflife-ai-products-api-openapi.yml
  format: yaml
  label: endoflife.ai Products API
  slug: endoflife-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-products-api-openapi.yml
- filename: endoflife-ai-sbom-api-openapi.yml
  format: yaml
  label: endoflife.ai Sbom API
  slug: endoflife-ai-sbom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-sbom-api-openapi.yml
- filename: endoflife-ai-score-api-openapi.yml
  format: yaml
  label: endoflife.ai Score API
  slug: endoflife-ai-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-score-api-openapi.yml
- filename: endoflife-ai-status-api-openapi.yml
  format: yaml
  label: endoflife.ai Status API
  slug: endoflife-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-status-api-openapi.yml
consequence_counts:
  read: 13
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: endoflife.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'endoflife.ai exposes 17 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: endoflife.ai
provider_slug: endoflife-ai
slug: endoflife-ai-agentic-access
source_filename: endoflife-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/endoflife-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 13\n    acting: 4\n  by_consequence:\n    read: 13\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/product/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/score/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/score/{slug}/{version}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status/{slug}/{version}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sbom\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sbom/watch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/metrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/badge/{slug}\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/badge/{slug}/{version}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/free\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/subscribe\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/alerts/confirm\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/unsubscribe\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/endoflife-ai/agentic-access/endoflife-ai-agentic-access.yml
summary_line: 17 operations · 4 acting
tags:
- Software
- Lifecycle
- Risk Management
- Open Data
- Free
---
