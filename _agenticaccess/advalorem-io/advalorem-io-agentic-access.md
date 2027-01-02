---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 18
api_specs:
- filename: advalorem-io-capabilities-api-openapi.yml
  format: yaml
  label: Ad Valorem Capabilities API
  slug: advalorem-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-capabilities-api-openapi.yml
- filename: advalorem-io-discovery-api-openapi.yml
  format: yaml
  label: Ad Valorem Discovery API
  slug: advalorem-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-discovery-api-openapi.yml
- filename: advalorem-io-intelligence-api-openapi.yml
  format: yaml
  label: Ad Valorem Intelligence API
  slug: advalorem-io-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-intelligence-api-openapi.yml
- filename: advalorem-io-jobs-api-openapi.yml
  format: yaml
  label: Ad Valorem Jobs API
  slug: advalorem-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-jobs-api-openapi.yml
- filename: advalorem-io-json-rpc-api-openapi.yml
  format: yaml
  label: Ad Valorem JSON RPC API
  slug: advalorem-io-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-json-rpc-api-openapi.yml
- filename: advalorem-io-ops-api-openapi.yml
  format: yaml
  label: Ad Valorem Ops API
  slug: advalorem-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-ops-api-openapi.yml
- filename: advalorem-io-outcomes-api-openapi.yml
  format: yaml
  label: Ad Valorem Outcomes API
  slug: advalorem-io-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-outcomes-api-openapi.yml
- filename: advalorem-io-preview-api-openapi.yml
  format: yaml
  label: Ad Valorem Preview API
  slug: advalorem-io-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-preview-api-openapi.yml
- filename: advalorem-io-providers-api-openapi.yml
  format: yaml
  label: Ad Valorem Providers API
  slug: advalorem-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-providers-api-openapi.yml
- filename: advalorem-io-x402-api-openapi.yml
  format: yaml
  label: Ad Valorem X402 API
  slug: advalorem-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-x402-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Ad Valorem Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agent/v1/rpc
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /outcomes/{planId}/quote
operation_count: 23
overview: 'Ad Valorem exposes 23 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 3 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ad Valorem
provider_slug: advalorem-io
slug: advalorem-io-agentic-access
source_filename: advalorem-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/advalorem-io-agentnet-execution-api-openapi.yml, openapi/advalorem-io-agentnet-outcomes-api-openapi.yml,\n  openapi/advalorem-io-mev-intelligence-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 5\n    connected: 18\n  by_consequence:\n    safety-critical: 1\n    read: 18\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /agent/v1/rpc\n  method: post\n  operationId: postAgentV1Rpc\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /agent/v1/health\n  method: get\n  operationId: getAgentV1Health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenapiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: getWellKnownX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outcomes/plan\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /outcomes/plans/{planId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outcomes/{planId}/quote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outcomes/{planId}/execute\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outcomes/{planId}/status\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outcomes/{planId}/result\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{jobId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{jobId}/result\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /providers/validate\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intelligence/liquidation-waves\n  method: get\n  operationId: liquidation_waves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/liquidation-waves\n  method: get\n  operationId: preview_liquidation_waves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intelligence/searcher-leaderboard\n  method: get\n  operationId: searcher_leaderboard\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/searcher-leaderboard\n  method: get\n  operationId: preview_searcher_leaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intelligence/builder-recommendation\n  method: get\n  operationId: builder_recommendation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/builder-recommendation\n  method: get\n  operationId: preview_builder_recommendation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intelligence/feed\n  method: get\n  operationId: feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/feed\n  method: get\n  operationId: preview_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/advalorem-io/agentic-access/advalorem-io-agentic-access.yml
summary_line: 23 operations · 5 acting · 1 human-in-the-loop
tags:
- Company
- MEV
- Ethereum
- x402
- MCP
- AI Agents
- Blockchain
- DeFi
- Liquidations
---
