---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: veli-orders-api-openapi.yml
  format: yaml
  label: Veli Orders API
  slug: veli-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-orders-api-openapi.yml
- filename: veli-performance-api-openapi.yml
  format: yaml
  label: Veli Performance API
  slug: veli-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-performance-api-openapi.yml
- filename: veli-portfolios-api-openapi.yml
  format: yaml
  label: Veli Portfolios API
  slug: veli-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-portfolios-api-openapi.yml
- filename: veli-positions-api-openapi.yml
  format: yaml
  label: Veli Positions API
  slug: veli-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-positions-api-openapi.yml
- filename: veli-strategies-api-openapi.yml
  format: yaml
  label: Veli Strategies API
  slug: veli-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-strategies-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Veli Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /portfolios/{portfolioId}/rebalance
operation_count: 10
overview: 'Veli exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Veli
provider_slug: veli
slug: veli-agentic-access
source_filename: veli-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/veli-orders-api-openapi.yml, openapi/veli-performance-api-openapi.yml, openapi/veli-portfolios-api-openapi.yml,\n  openapi/veli-positions-api-openapi.yml, openapi/veli-strategies-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 4\n    connected: 6\n  by_consequence:\n    physical: 1\n    read: 6\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /portfolios/{portfolioId}/rebalance\n  method: post\n  operationId: rebalancePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolios/{portfolioId}/performance\n  method: get\n  operationId: getPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios\n  method: get\n  operationId: listPortfolios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios\n  method: post\n  operationId: createPortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolios/{portfolioId}\n  method: get\n  operationId:\
  \ getPortfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios/{portfolioId}\n  method: delete\n  operationId: closePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolios/{portfolioId}/rebalance\n  method: post\n  operationId: rebalancePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolios/{portfolioId}/positions\n  method: get\n  operationId: getPositions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /strategies\n  method: get\n  operationId: listStrategies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /strategies/{strategyId}\n  method: get\n  operationId: getStrategy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/veli/agentic-access/veli-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Cryptocurrency
- DeFi
- Finance
- Investment
- Portfolio Management
---
