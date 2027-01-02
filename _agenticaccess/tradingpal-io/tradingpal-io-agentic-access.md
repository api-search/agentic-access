---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 20
api_specs:
- filename: tradingpal-io-account-api-openapi.yml
  format: yaml
  label: TradingPal Account API
  slug: tradingpal-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-account-api-openapi.yml
- filename: tradingpal-io-demo-api-openapi.yml
  format: yaml
  label: TradingPal Demo API
  slug: tradingpal-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-demo-api-openapi.yml
- filename: tradingpal-io-docs-api-openapi.yml
  format: yaml
  label: TradingPal Docs API
  slug: tradingpal-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-docs-api-openapi.yml
- filename: tradingpal-io-families-api-openapi.yml
  format: yaml
  label: TradingPal Families API
  slug: tradingpal-io-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-families-api-openapi.yml
- filename: tradingpal-io-keys-api-openapi.yml
  format: yaml
  label: TradingPal Keys API
  slug: tradingpal-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-keys-api-openapi.yml
- filename: tradingpal-io-patterns-api-openapi.yml
  format: yaml
  label: TradingPal Patterns API
  slug: tradingpal-io-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-patterns-api-openapi.yml
- filename: tradingpal-io-scan-api-openapi.yml
  format: yaml
  label: TradingPal Scan API
  slug: tradingpal-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-scan-api-openapi.yml
- filename: tradingpal-io-tickers-api-openapi.yml
  format: yaml
  label: TradingPal Tickers API
  slug: tradingpal-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-tickers-api-openapi.yml
consequence_counts:
  read: 20
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: TradingPal Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /keys/{key_id}
operation_count: 24
overview: 'TradingPal exposes 24 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TradingPal
provider_slug: tradingpal-io
slug: tradingpal-io-agentic-access
source_filename: tradingpal-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tradingpal-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 20\n    acting: 4\n  by_consequence:\n    read: 20\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: get\n  operationId: index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /skill.md\n  method: get\n  operationId: skillMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan\n  method: get\n  operationId: getScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track-record\n  method: get\n  operationId: getFilterTrackRecord\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers\n  method: get\n  operationId: listTrackedTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers\n  method: patch\n  operationId: updateTrackedTickers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - patterns\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickers\n  method: put\n  operationId: setTrackedTickers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - patterns\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickers/{symbol}/patterns\n  method: get\n  operationId: getTickerPatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/history\n  method: get\n  operationId: getPatternHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/similar\n  method: get\n  operationId: getSimilarTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/chart.png\n  method: get\n  operationId:\
  \ getPatternChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/{token}.png\n  method: get\n  operationId: chartLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /families\n  method: get\n  operationId: listFamilies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /families/{family}/stats\n  method: get\n  operationId: getFamilyStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /universe\n  method: get\n  operationId: listUniverse\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /demo\n  method: get\n  operationId: demoIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /demo/{symbol}\n  method: get\n  operationId: demoPatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /demo/{symbol}/chart.png\n  method: get\n  operationId: demoChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - patterns\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/{key_id}\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tradingpal-io/agentic-access/tradingpal-io-agentic-access.yml
summary_line: 24 operations · 4 acting · 1 human-in-the-loop
tags:
- Finance
- Stock Market
- Cryptocurrency
- Trading Tools
- Breakout Scanner
---
