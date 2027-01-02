---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: polytest-io-account-api-openapi.yml
  format: yaml
  label: PolyTest Account API
  slug: polytest-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-account-api-openapi.yml
- filename: polytest-io-health-api-openapi.yml
  format: yaml
  label: PolyTest Health API
  slug: polytest-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-health-api-openapi.yml
- filename: polytest-io-markets-api-openapi.yml
  format: yaml
  label: PolyTest Markets API
  slug: polytest-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-markets-api-openapi.yml
- filename: polytest-io-snapshots-api-openapi.yml
  format: yaml
  label: PolyTest Snapshots API
  slug: polytest-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-snapshots-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PolyTest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'PolyTest exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PolyTest
provider_slug: polytest-io
slug: polytest-io-agentic-access
source_filename: polytest-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/polytest-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /markets\n  method: get\n  operationId: listMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/{id}\n  method: get\n  operationId: getMarketById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/by-slug/{slug}\n  method: get\n  operationId: getMarketBySlug\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/{id}/snapshots\n  method: get\n  operationId: listSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/{id}/snapshots/at\n  method: get\n  operationId: getSnapshotAt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /limits\n  method: get\n  operationId: getLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n"
source_yaml_url: https://artifacts.apis.io/polytest-io/agentic-access/polytest-io-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Prediction Markets
- Polymarket
- Backtesting
- Market Data
- Trading
- Cryptocurrency
- Historical Data
- MCP
---
