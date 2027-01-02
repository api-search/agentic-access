---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 16
api_specs:
- filename: splashsports-account-api-openapi.yml
  format: yaml
  label: Splashsports Account API
  slug: splashsports-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-account-api-openapi.yml
- filename: splashsports-activity-api-openapi.yml
  format: yaml
  label: Splashsports Activity API
  slug: splashsports-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-activity-api-openapi.yml
- filename: splashsports-combos-api-openapi.yml
  format: yaml
  label: Splashsports Combos API
  slug: splashsports-combos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-combos-api-openapi.yml
- filename: splashsports-discover-api-openapi.yml
  format: yaml
  label: Splashsports Discover API
  slug: splashsports-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-discover-api-openapi.yml
- filename: splashsports-events-api-openapi.yml
  format: yaml
  label: Splashsports Events API
  slug: splashsports-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-events-api-openapi.yml
- filename: splashsports-markets-api-openapi.yml
  format: yaml
  label: Splashsports Markets API
  slug: splashsports-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-markets-api-openapi.yml
- filename: splashsports-orders-api-openapi.yml
  format: yaml
  label: Splashsports Orders API
  slug: splashsports-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-orders-api-openapi.yml
- filename: splashsports-positions-api-openapi.yml
  format: yaml
  label: Splashsports Positions API
  slug: splashsports-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-positions-api-openapi.yml
- filename: splashsports-sub-categories-api-openapi.yml
  format: yaml
  label: Splashsports Sub Categories API
  slug: splashsports-sub-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splashsports/openapi/splashsports-sub-categories-api-openapi.yml
consequence_counts:
  physical: 4
  read: 16
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Splashsports Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /combos/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trading/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trading/orders/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /trading/orders/{id}
operation_count: 21
overview: 'Splashsports exposes 21 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 1 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Splashsports
provider_slug: splashsports
slug: splashsports-agentic-access
source_filename: splashsports-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/splashsports-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 16\n    acting: 5\n  by_consequence:\n    read: 16\n    physical: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /discover\n  method: get\n  operationId: getDiscover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sub_categories\n  method: get\n  operationId: listSubCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prediction_markets\n\
  \  method: get\n  operationId: listMarketGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prediction_markets/promoted\n  method: get\n  operationId: listPromotedMarketGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prediction_markets/{id}\n  method: get\n  operationId: getMarketGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{event_id}/details\n  method: get\n  operationId: getEventDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trading/orders\n  method: post\n  operationId: placeOrder\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trading/orders/{id}\n  method: delete\n  operationId: cancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trading/orders/cancel\n  method: post\n  operationId: cancelOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /combos/validate\n  method: post\n  operationId: validateCombo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /combos/quote\n  method: post\n  operationId: quoteCombo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /combos/orders\n  method: post\n  operationId: submitCombo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /positions\n  method: get\n  operationId: listPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /positions/{id}\n  method: get\n  operationId: getPosition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /positions/market/{market_id}\n  method: get\n  operationId: getPositionByMarket\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/summary\n  method: get\n  operationId: getPortfolioSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/splashsports/agentic-access/splashsports-agentic-access.yml
summary_line: 21 operations · 5 acting
tags:
- Company
- Fantasy Sports
- Gaming
- Contests
- Community
---
