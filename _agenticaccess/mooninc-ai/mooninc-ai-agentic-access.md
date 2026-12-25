---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 11
api_specs:
- filename: mooninc-ai-check-api-openapi.yml
  format: yaml
  label: Moon Inc. Check API
  slug: mooninc-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-check-api-openapi.yml
- filename: mooninc-ai-commerce-api-openapi.yml
  format: yaml
  label: Moon Inc. Commerce API
  slug: mooninc-ai-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-commerce-api-openapi.yml
- filename: mooninc-ai-health-api-openapi.yml
  format: yaml
  label: Moon Inc. Health API
  slug: mooninc-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-health-api-openapi.yml
- filename: mooninc-ai-names-api-openapi.yml
  format: yaml
  label: Moon Inc. Names API
  slug: mooninc-ai-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-names-api-openapi.yml
- filename: mooninc-ai-prices-api-openapi.yml
  format: yaml
  label: Moon Inc. Prices API
  slug: mooninc-ai-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-prices-api-openapi.yml
- filename: mooninc-ai-suggest-api-openapi.yml
  format: yaml
  label: Moon Inc. Suggest API
  slug: mooninc-ai-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-suggest-api-openapi.yml
- filename: mooninc-ai-tools-api-openapi.yml
  format: yaml
  label: Moon Inc. Tools API
  slug: mooninc-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mooninc-ai/openapi/mooninc-ai-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Moon Inc. Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/paid/bulk-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sandbox/paid/bulk-check
operation_count: 15
overview: 'Moon Inc. exposes 15 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 2 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Moon Inc.
provider_slug: mooninc-ai
slug: mooninc-ai-agentic-access
source_filename: mooninc-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/mooninc-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 11\n    acting: 4\n  by_consequence:\n    read: 11\n    write: 2\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/check\n  method: get\n  operationId: api_check_api_v1_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check\n  method: post\n  operationId: api_check_post_api_v1_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/check/{domain}\n  method: get\n  operationId: api_check_one_api_v1_check__domain__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/suggest\n  method: get\n  operationId: api_suggest_api_v1_suggest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices/{tld}\n  method: get\n  operationId: api_price_api_v1_prices__tld__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices\n  method: get\n  operationId: api_prices_api_v1_prices_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools\n  method: get\n  operationId: tools_index_api_v1_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{fmt}\n  method: get\n  operationId: tools_fmt_api_v1_tools__fmt__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/names/generate\n  method: get\n  operationId: api_generate_get_api_v1_names_generate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/names/generate\n  method: post\n  operationId: api_generate_api_v1_names_generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sandbox/paid/bulk-check\n  method: post\n  operationId: sandbox_bulk_api_v1_sandbox_paid_bulk_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/paid/bulk-check\n  method: post\n  operationId: paid_bulk_route_api_v1_paid_bulk_check_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/sandbox/paid/sign\n  method: get\n  operationId: sandbox_sign_api_v1_sandbox_paid_sign_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commerce/catalog\n  method: get\n  operationId: catalog_api_v1_commerce_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mooninc-ai/agentic-access/mooninc-ai-agentic-access.yml
summary_line: 15 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Domains
- Domain Availability
- DNS
- MCP
- Artificial Intelligence
- Technology Studio
---
