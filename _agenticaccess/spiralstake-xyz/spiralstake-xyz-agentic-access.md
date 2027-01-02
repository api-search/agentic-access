---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 19
api_specs:
- filename: spiralstake-xyz-app-api-openapi.yml
  format: yaml
  label: Spiral Stake App API
  slug: spiralstake-xyz-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-app-api-openapi.yml
- filename: spiralstake-xyz-collateral-api-openapi.yml
  format: yaml
  label: Spiral Stake Collateral API
  slug: spiralstake-xyz-collateral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-collateral-api-openapi.yml
- filename: spiralstake-xyz-health-api-openapi.yml
  format: yaml
  label: Spiral Stake Health API
  slug: spiralstake-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-health-api-openapi.yml
- filename: spiralstake-xyz-markets-api-openapi.yml
  format: yaml
  label: Spiral Stake Markets API
  slug: spiralstake-xyz-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-markets-api-openapi.yml
- filename: spiralstake-xyz-ops-api-openapi.yml
  format: yaml
  label: Spiral Stake Ops API
  slug: spiralstake-xyz-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-ops-api-openapi.yml
- filename: spiralstake-xyz-partner-api-openapi.yml
  format: yaml
  label: Spiral Stake Partner API
  slug: spiralstake-xyz-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-partner-api-openapi.yml
- filename: spiralstake-xyz-prices-api-openapi.yml
  format: yaml
  label: Spiral Stake Prices API
  slug: spiralstake-xyz-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-prices-api-openapi.yml
- filename: spiralstake-xyz-public-api-openapi.yml
  format: yaml
  label: Spiral Stake Public API
  slug: spiralstake-xyz-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-public-api-openapi.yml
- filename: spiralstake-xyz-ready-api-openapi.yml
  format: yaml
  label: Spiral Stake Ready API
  slug: spiralstake-xyz-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-ready-api-openapi.yml
- filename: spiralstake-xyz-stable-apy-api-openapi.yml
  format: yaml
  label: Spiral Stake Stable Apy API
  slug: spiralstake-xyz-stable-apy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-stable-apy-api-openapi.yml
- filename: spiralstake-xyz-strategies-api-openapi.yml
  format: yaml
  label: Spiral Stake Strategies API
  slug: spiralstake-xyz-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-strategies-api-openapi.yml
consequence_counts:
  physical: 2
  read: 19
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Spiral Stake Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/equity/deposit/build
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/equity/simulate
operation_count: 24
overview: 'Spiral Stake exposes 24 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Spiral Stake
provider_slug: spiralstake-xyz
slug: spiralstake-xyz-agentic-access
source_filename: spiralstake-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/spiralstake-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 19\n    acting: 5\n  by_consequence:\n    read: 19\n    write: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/strategies\n  method: get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/strategies/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stable-apy\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tvl\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/app/markets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/borrow-apy-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/markets/{id}/borrow-apy-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collateral/apy-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collateral/{id}/apy-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/{id}/incentive-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/partner/leverage/simulate\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/leverage/build\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/manage/build\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/equity/simulate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/equity/deposit/build\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/equity/exit/build\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/positions/{address}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ops/portfolios\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ops/portfolio/{address}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices/chart\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices/ohlcv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/spiralstake-xyz/agentic-access/spiralstake-xyz-agentic-access.yml
summary_line: 24 operations · 5 acting
tags:
- Blockchain
- DeFi
- Leverage
- Protocol
- Open Source
---
