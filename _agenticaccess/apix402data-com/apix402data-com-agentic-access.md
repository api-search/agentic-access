---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 9
api_specs:
- filename: apix402data-com-census402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data census402 · Paid Intelligence API
  slug: apix402data-com-census402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-census402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-demand402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data demand402 · Paid Intelligence API
  slug: apix402data-com-demand402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-demand402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-discovery-api-openapi.yml
  format: yaml
  label: apix402data Discovery API
  slug: apix402data-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-discovery-api-openapi.yml
- filename: apix402data-com-gateway402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data gateway402 · Free Highway API
  slug: apix402data-com-gateway402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-gateway402-free-highway-api-openapi.yml
- filename: apix402data-com-intel402-paid-intelligence-api-openapi.yml
  format: yaml
  label: apix402data intel402 · Paid Intelligence API
  slug: apix402data-com-intel402-paid-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-intel402-paid-intelligence-api-openapi.yml
- filename: apix402data-com-market-intelligence-api-openapi.yml
  format: yaml
  label: apix402data Market Intelligence API
  slug: apix402data-com-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-market-intelligence-api-openapi.yml
- filename: apix402data-com-pilot402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data pilot402 · Free Highway API
  slug: apix402data-com-pilot402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-pilot402-free-highway-api-openapi.yml
- filename: apix402data-com-root-api-openapi.yml
  format: yaml
  label: apix402data Root API
  slug: apix402data-com-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-root-api-openapi.yml
- filename: apix402data-com-routing-api-openapi.yml
  format: yaml
  label: apix402data Routing API
  slug: apix402data-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-routing-api-openapi.yml
- filename: apix402data-com-subscriptions-api-openapi.yml
  format: yaml
  label: apix402data Subscriptions API
  slug: apix402data-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-subscriptions-api-openapi.yml
- filename: apix402data-com-verify402-free-highway-api-openapi.yml
  format: yaml
  label: apix402data verify402 · Free Highway API
  slug: apix402data-com-verify402-free-highway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apix402data-com/openapi/apix402data-com-verify402-free-highway-api-openapi.yml
consequence_counts:
  physical: 3
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: apix402data Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/gate402
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/intel402
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402pilot
operation_count: 16
overview: 'apix402data exposes 16 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 4 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: apix402data
provider_slug: apix402data-com
slug: apix402data-com-agentic-access
source_filename: apix402data-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/apix402data-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 9\n    acting: 7\n  by_consequence:\n    read: 9\n    write: 4\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/catalog\n  method: get\n  operationId: v1_catalog_v1_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscribe\n  method: post\n  operationId: v1_subscribe_v1_subscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/unsubscribe\n  method: post\n  operationId: v1_unsubscribe_v1_unsubscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/route\n  method: post\n  operationId: v1_route_v1_route_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intel/demand\n  method: get\n  operationId: v1_intel_demand_v1_intel_demand_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/benchmarks\n  method: get\n  operationId: v1_intel_benchmarks_v1_intel_benchmarks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/sellers\n  method: get\n  operationId: v1_intel_sellers_v1_intel_sellers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402pilot\n  method: post\n  operationId: api_pilot402_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/gate402\n  method: post\n  operationId: api_gateway402_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/verify402\n  method: post\n  operationId: api_verify402_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intel402\n  method: post\n  operationId: api_intel402_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n   \
  \   purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/demand402\n  method: get\n  operationId: api_demand402_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/census\n  method: get\n  operationId: api_census402_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: well_known_jwks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: well_known_agent_card_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/apix402data-com/agentic-access/apix402data-com-agentic-access.yml
summary_line: 16 operations · 7 acting
tags:
- Company
- x402
- HTTP 402
- MCP
- AI Agents
- Payments
- Stablecoins
- Market Intelligence
- API Discovery
---
