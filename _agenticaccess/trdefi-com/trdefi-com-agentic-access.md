---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 10
api_specs:
- filename: trdefi-com-badges-api-openapi.yml
  format: yaml
  label: TRDEFI Badges API
  slug: trdefi-com-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-badges-api-openapi.yml
- filename: trdefi-com-catalogue-api-openapi.yml
  format: yaml
  label: TRDEFI Catalogue API
  slug: trdefi-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-catalogue-api-openapi.yml
- filename: trdefi-com-demo-api-openapi.yml
  format: yaml
  label: TRDEFI Demo API
  slug: trdefi-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-demo-api-openapi.yml
- filename: trdefi-com-fusion-api-openapi.yml
  format: yaml
  label: TRDEFI Fusion API
  slug: trdefi-com-fusion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-fusion-api-openapi.yml
- filename: trdefi-com-positions-api-openapi.yml
  format: yaml
  label: TRDEFI Positions API
  slug: trdefi-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-positions-api-openapi.yml
- filename: trdefi-com-quotes-api-openapi.yml
  format: yaml
  label: TRDEFI Quotes API
  slug: trdefi-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-quotes-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TRDEFI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/fusion/prepare
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/fusion/submit
operation_count: 15
overview: 'TRDEFI exposes 15 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TRDEFI
provider_slug: trdefi-com
slug: trdefi-com-agentic-access
source_filename: trdefi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/trdefi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 10\n    acting: 5\n  by_consequence:\n    read: 10\n    write: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chains\n  method: get\n  operationId: listChains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/strategies\n  method: get\n\
  \  operationId: listStrategies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quote\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/strategy-detail\n  method: get\n  operationId: getStrategyDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/badge\n  method: get\n  operationId: getBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pilot\n  method: get\n  operationId: getPilot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/balances\n  method: get\n  operationId: getBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/positions\n  method: post\n  operationId: preparePosition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps\n  method: post\n  operationId: prepareSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/positions/{positionId}\n  method: get\n  operationId: getPosition\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/strategy-inventory\n  method: get\n  operationId: getStrategyInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fusion/quote\n  method: post\n  operationId: fusionQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fusion/prepare\n  method: post\n  operationId: fusionPrepare\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fusion/submit\n  method: post\n  operationId: fusionSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/trdefi-com/agentic-access/trdefi-com-agentic-access.yml
summary_line: 15 operations · 5 acting
tags:
- Non-Custodial Wallet
- Multi-Chain
---
