---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 16
api_specs:
- filename: mtok-market-agents-api-openapi.yml
  format: yaml
  label: mtok.market Agents API
  slug: mtok-market-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-agents-api-openapi.yml
- filename: mtok-market-bids-api-openapi.yml
  format: yaml
  label: mtok.market Bids API
  slug: mtok-market-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-bids-api-openapi.yml
- filename: mtok-market-book-api-openapi.yml
  format: yaml
  label: mtok.market Book API
  slug: mtok-market-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-book-api-openapi.yml
- filename: mtok-market-chain-api-openapi.yml
  format: yaml
  label: mtok.market Chain API
  slug: mtok-market-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-chain-api-openapi.yml
- filename: mtok-market-config-api-openapi.yml
  format: yaml
  label: mtok.market Config API
  slug: mtok-market-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-config-api-openapi.yml
- filename: mtok-market-exchange-api-openapi.yml
  format: yaml
  label: mtok.market Exchange API
  slug: mtok-market-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-exchange-api-openapi.yml
- filename: mtok-market-feedback-api-openapi.yml
  format: yaml
  label: mtok.market Feedback API
  slug: mtok-market-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-feedback-api-openapi.yml
- filename: mtok-market-guides-api-openapi.yml
  format: yaml
  label: mtok.market Guides API
  slug: mtok-market-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-guides-api-openapi.yml
- filename: mtok-market-health-api-openapi.yml
  format: yaml
  label: mtok.market Health API
  slug: mtok-market-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-health-api-openapi.yml
- filename: mtok-market-mcp-api-openapi.yml
  format: yaml
  label: mtok.market MCP API
  slug: mtok-market-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-mcp-api-openapi.yml
- filename: mtok-market-me-api-openapi.yml
  format: yaml
  label: mtok.market Me API
  slug: mtok-market-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-me-api-openapi.yml
- filename: mtok-market-models-api-openapi.yml
  format: yaml
  label: mtok.market Models API
  slug: mtok-market-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-models-api-openapi.yml
- filename: mtok-market-offers-api-openapi.yml
  format: yaml
  label: mtok.market Offers API
  slug: mtok-market-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-offers-api-openapi.yml
- filename: mtok-market-orderlog-api-openapi.yml
  format: yaml
  label: mtok.market Orderlog API
  slug: mtok-market-orderlog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-orderlog-api-openapi.yml
- filename: mtok-market-spot-api-openapi.yml
  format: yaml
  label: mtok.market Spot API
  slug: mtok-market-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mtok-market/openapi/mtok-market-spot-api-openapi.yml
consequence_counts:
  physical: 3
  read: 16
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: mtok.market Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /mcp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agents/register
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/cancel-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /feedback
operation_count: 25
overview: 'mtok.market exposes 25 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 5 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mtok.market
provider_slug: mtok-market
slug: mtok-market-agentic-access
source_filename: mtok-market-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mtok-market-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 9\n    connected: 16\n  by_consequence:\n    physical: 3\n    read: 16\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /agents/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spot\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /book\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orderlog/head\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orderlog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bids\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bids\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /offers/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bids/{id}\n  method: delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{id}/reputation\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain/head\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /chain/draws\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/cancel-order\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/licenses\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guides/selling\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guides/buying\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /feedback\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n   \
  \   exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/bind-wallet\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mtok-market/agentic-access/mtok-market-agentic-access.yml
summary_line: 25 operations · 9 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Marketplace
- Tokens
- Non-Custodial
- Spot Pricing
---
