---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 14
api_specs:
- filename: stocksonchain-io-actions-json-api-openapi.yml
  format: yaml
  label: Stocks On Chain Actions.json API
  slug: stocksonchain-io-actions-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-actions-json-api-openapi.yml
- filename: stocksonchain-io-addresses-json-api-openapi.yml
  format: yaml
  label: Stocks On Chain Addresses.json API
  slug: stocksonchain-io-addresses-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-addresses-json-api-openapi.yml
- filename: stocksonchain-io-agent-api-openapi.yml
  format: yaml
  label: Stocks On Chain Agent API
  slug: stocksonchain-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-agent-api-openapi.yml
- filename: stocksonchain-io-events-json-api-openapi.yml
  format: yaml
  label: Stocks On Chain Events.json API
  slug: stocksonchain-io-events-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-events-json-api-openapi.yml
- filename: stocksonchain-io-feedback-api-openapi.yml
  format: yaml
  label: Stocks On Chain Feedback API
  slug: stocksonchain-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-feedback-api-openapi.yml
- filename: stocksonchain-io-history-api-openapi.yml
  format: yaml
  label: Stocks On Chain History API
  slug: stocksonchain-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-history-api-openapi.yml
- filename: stocksonchain-io-pulse-json-api-openapi.yml
  format: yaml
  label: Stocks On Chain Pulse.json API
  slug: stocksonchain-io-pulse-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-pulse-json-api-openapi.yml
- filename: stocksonchain-io-tickers-json-api-openapi.yml
  format: yaml
  label: Stocks On Chain Tickers.json API
  slug: stocksonchain-io-tickers-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-tickers-json-api-openapi.yml
- filename: stocksonchain-io-tokens-api-openapi.yml
  format: yaml
  label: Stocks On Chain Tokens API
  slug: stocksonchain-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-tokens-api-openapi.yml
- filename: stocksonchain-io-tokens-json-api-openapi.yml
  format: yaml
  label: Stocks On Chain Tokens.json API
  slug: stocksonchain-io-tokens-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-tokens-json-api-openapi.yml
- filename: stocksonchain-io-tradfi-json-api-openapi.yml
  format: yaml
  label: Stocks On Chain Tradfi.json API
  slug: stocksonchain-io-tradfi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stocksonchain-io/openapi/stocksonchain-io-tradfi-json-api-openapi.yml
consequence_counts:
  read: 14
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Stocks On Chain Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Stocks On Chain exposes 15 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stocks On Chain
provider_slug: stocksonchain-io
slug: stocksonchain-io-agentic-access
source_filename: stocksonchain-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/stocksonchain-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 14\n    acting: 1\n  by_consequence:\n    read: 14\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /feedback\n  method: get\n  operationId: describeFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: reportGap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tokens.json\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tokens/{slug}.json\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events.json\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tradfi.json\n  method: get\n  operationId: listTradfiTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tickers.json\n  method: get\n\
  \  operationId: listOnChainTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pulse.json\n  method: get\n  operationId: getPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/actions.json\n  method: get\n  operationId: listLatestActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/addresses.json\n  method: get\n  operationId: listAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/history/totals.json\n  method: get\n  operationId: listHistoryTotals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/history/{slug}.json\n  method: get\n  operationId: getStockHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/manifest.json\n  method: get\n  operationId: getAgentManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/dataset.json\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/history.json\n  method: get\n  operationId: getBulkHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stocksonchain-io/agentic-access/stocksonchain-io-agentic-access.yml
summary_line: 15 operations · 1 acting
tags:
- Company
- Finance
- Blockchain
- Tokenization
- Data
---
