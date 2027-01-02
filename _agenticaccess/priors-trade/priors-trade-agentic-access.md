---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 13
api_specs:
- filename: priors-trade-credit-api-openapi.yml
  format: yaml
  label: Priors Credit API
  slug: priors-trade-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priors-trade/openapi/priors-trade-credit-api-openapi.yml
- filename: priors-trade-media-api-openapi.yml
  format: yaml
  label: Priors Media API
  slug: priors-trade-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priors-trade/openapi/priors-trade-media-api-openapi.yml
- filename: priors-trade-pool-api-openapi.yml
  format: yaml
  label: Priors Pool API
  slug: priors-trade-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priors-trade/openapi/priors-trade-pool-api-openapi.yml
- filename: priors-trade-stocks-api-openapi.yml
  format: yaml
  label: Priors Stocks API
  slug: priors-trade-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priors-trade/openapi/priors-trade-stocks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 13
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Priors Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/media/image
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/media/video
operation_count: 17
overview: 'Priors exposes 17 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Priors
provider_slug: priors-trade
slug: priors-trade-agentic-access
source_filename: priors-trade-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/priors-trade-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 13\n    acting: 4\n  by_consequence:\n    read: 13\n    write: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/report/{agentId}\n  method: get\n  operationId: creditReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/score/{agentId}\n  method: get\n  operationId: score\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/file/{agentId}\n\
  \  method: get\n  operationId: agentFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/explain/{agentId}\n  method: get\n  operationId: explainScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screen\n  method: post\n  operationId: screen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/wallet/{address}\n  method: get\n  operationId: walletFootprint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/income/{agentId}\n \
  \ method: get\n  operationId: incomeStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pool/day\n  method: get\n  operationId: poolDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch\n  method: post\n  operationId: watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/late\n  method: get\n  operationId: lateLoans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/backer/{agentId}\n  method: get\n  operationId: backerLedger\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stock-line/{symbol}\n  method: get\n  operationId: stockLine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stocks/holds\n  method: get\n  operationId: stockHolds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credit/{agentId}\n  method: get\n  operationId: creditHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/image\n  method: post\n  operationId: mediaImage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/video\n  method: post\n  operationId: mediaVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/{id}\n  method: get\n  operationId: mediaStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/priors-trade/agentic-access/priors-trade-agentic-access.yml
summary_line: 17 operations · 4 acting
tags:
- Finance
- Cryptocurrency
- Artificial Intelligence
- Lending
- DeFi
---
