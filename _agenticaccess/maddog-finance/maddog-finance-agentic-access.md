---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: maddog-finance-access-api-openapi.yml
  format: yaml
  label: MADDOG Access API
  slug: maddog-finance-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-access-api-openapi.yml
- filename: maddog-finance-backtesting-api-openapi.yml
  format: yaml
  label: MADDOG Backtesting API
  slug: maddog-finance-backtesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-backtesting-api-openapi.yml
- filename: maddog-finance-market-data-api-openapi.yml
  format: yaml
  label: MADDOG Market data API
  slug: maddog-finance-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-market-data-api-openapi.yml
- filename: maddog-finance-market-statistics-api-openapi.yml
  format: yaml
  label: MADDOG Market statistics API
  slug: maddog-finance-market-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-market-statistics-api-openapi.yml
- filename: maddog-finance-service-api-openapi.yml
  format: yaml
  label: MADDOG Service API
  slug: maddog-finance-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-service-api-openapi.yml
consequence_counts:
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MADDOG Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'MADDOG exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MADDOG
provider_slug: maddog-finance
slug: maddog-finance-agentic-access
source_filename: maddog-finance-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/maddog-finance-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 6\n    acting: 3\n  by_consequence:\n    read: 6\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/domestic-futures\n  method: get\n  operationId: listDomesticFutures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getServiceInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId:\
  \ getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brooks/{symbol}\n  method: get\n  operationId: getBrooksEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/close-curve/{symbol}\n  method: get\n  operationId: getCloseCurve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brooks/backtest\n  method: post\n  operationId: backtestBrooksEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access/free-key\n  method:\
  \ post\n  operationId: requestFreeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scoreboard\n  method: get\n  operationId: getScoreboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/maddog-finance/agentic-access/maddog-finance-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Artificial Intelligence
- Trading
- Finance
- Analytics
- Price-Action
---
