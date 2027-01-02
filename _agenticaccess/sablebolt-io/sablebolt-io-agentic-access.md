---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: sablebolt-io-catalog-api-openapi.yml
  format: yaml
  label: Sablebolt Catalog API
  slug: sablebolt-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-catalog-api-openapi.yml
- filename: sablebolt-io-market-api-openapi.yml
  format: yaml
  label: Sablebolt Market API
  slug: sablebolt-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-market-api-openapi.yml
- filename: sablebolt-io-pricing-api-openapi.yml
  format: yaml
  label: Sablebolt Pricing API
  slug: sablebolt-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-pricing-api-openapi.yml
- filename: sablebolt-io-swaps-api-openapi.yml
  format: yaml
  label: Sablebolt Swaps API
  slug: sablebolt-io-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-swaps-api-openapi.yml
- filename: sablebolt-io-system-api-openapi.yml
  format: yaml
  label: Sablebolt System API
  slug: sablebolt-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-system-api-openapi.yml
consequence_counts:
  read: 10
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sablebolt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Sablebolt exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sablebolt
provider_slug: sablebolt-io
slug: sablebolt-io-agentic-access
source_filename: sablebolt-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/sablebolt-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routes\n  method: get\n  operationId: listRoutes\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/limits\n  method: get\n  operationId: getLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quote\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quote\n  method: post\n  operationId: postQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/address/validate\n  method: post\n  operationId: validateAddress\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swaps\n  method: post\n  operationId: createSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps/{id}\n  method: get\n  operationId: getSwap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swaps/{id}/notify\n  method: post\n  operationId: subscribeSwapNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/swaps/{id}/notify\n  method: delete\n  operationId: unsubscribeSwapNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/market/prices\n  method: get\n  operationId: getMarketPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/chart/{id}\n  method: get\n  operationId: getMarketChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/network/{chain}\n  method: get\n  operationId: getNetworkStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sablebolt-io/agentic-access/sablebolt-io-agentic-access.yml
summary_line: 14 operations · 4 acting
tags:
- Crypto Swaps
- Privacy
- No Account
- AI-powered
- Payment Links
---
