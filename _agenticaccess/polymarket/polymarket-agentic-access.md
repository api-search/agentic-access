---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: polymarket-asyncapi.yml
  format: yaml
  label: Polymarket WebSocket
  slug: websocket
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/polymarket/refs/heads/main/asyncapi/polymarket-asyncapi.yml
- filename: polymarket-clob-market-data-api-openapi.yml
  format: yaml
  label: Polymarket CLOB Market Data API
  slug: polymarket-clob-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-clob-market-data-api-openapi.yml
- filename: polymarket-clob-trade-api-openapi.yml
  format: yaml
  label: Polymarket CLOB Trade API
  slug: polymarket-clob-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-clob-trade-api-openapi.yml
- filename: polymarket-gamma-events-api-openapi.yml
  format: yaml
  label: Polymarket Gamma Events API
  slug: polymarket-gamma-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-gamma-events-api-openapi.yml
- filename: polymarket-gamma-markets-api-openapi.yml
  format: yaml
  label: Polymarket Gamma Markets API
  slug: polymarket-gamma-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-gamma-markets-api-openapi.yml
- filename: polymarket-blp-api-openapi.yml
  format: yaml
  label: Polymarket Blp API
  slug: polymarket-blp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-blp-api-openapi.yml
- filename: polymarket-data-api-openapi.yml
  format: yaml
  label: Polymarket Data API
  slug: polymarket-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-data-api-openapi.yml
- filename: polymarket-info-api-openapi.yml
  format: yaml
  label: Polymarket Info API
  slug: polymarket-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-info-api-openapi.yml
- filename: polymarket-market-data-api-openapi.yml
  format: yaml
  label: Polymarket Market Data API
  slug: polymarket-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-market-data-api-openapi.yml
- filename: polymarket-markets-api-openapi.yml
  format: yaml
  label: Polymarket Markets API
  slug: polymarket-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-markets-api-openapi.yml
- filename: polymarket-notifications-api-openapi.yml
  format: yaml
  label: Polymarket Notifications API
  slug: polymarket-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-notifications-api-openapi.yml
- filename: polymarket-rebates-api-openapi.yml
  format: yaml
  label: Polymarket Rebates API
  slug: polymarket-rebates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-rebates-api-openapi.yml
- filename: polymarket-rewards-api-openapi.yml
  format: yaml
  label: Polymarket Rewards API
  slug: polymarket-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-rewards-api-openapi.yml
- filename: polymarket-account-api-openapi.yml
  format: yaml
  label: Polymarket Account API
  slug: polymarket-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-account-api-openapi.yml
- filename: polymarket-trade-api-openapi.yml
  format: yaml
  label: Polymarket Trade API
  slug: polymarket-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-trade-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Polymarket Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order
operation_count: 5
overview: 'Polymarket exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Polymarket
provider_slug: polymarket
slug: polymarket-agentic-access
source_filename: polymarket-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/polymarket-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 1\n    connected: 4\n  by_consequence:\n    physical: 1\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /order\n  method: post\n  operationId: postNewOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /midpoint\n  method: get\n  operationId: getMidpointPrice\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time\n  method: get\n  operationId: getServerTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/{id}\n  method: get\n  operationId: getMarketById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/polymarket/agentic-access/polymarket-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Prediction Markets
- DeFi
- Polygon
- Order Book
- Cryptocurrency
- Markets
- Polymarket
- Real-Time
---
