---
acting_count: 0
action_class_counts:
  connected: 23
api_specs:
- filename: aperiodic-io-live-feed-asyncapi.yml
  format: yaml
  label: Aperiodic Live Feed
  slug: aperiodic-live-feed
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/aperiodic-io/asyncapi/aperiodic-io-live-feed-asyncapi.yml
- filename: aperiodic-io-derivatives-api-openapi.yml
  format: yaml
  label: Aperiodic Derivatives API
  slug: aperiodic-io-derivatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-derivatives-api-openapi.yml
- filename: aperiodic-io-indices-api-openapi.yml
  format: yaml
  label: Aperiodic Indices API
  slug: aperiodic-io-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-indices-api-openapi.yml
- filename: aperiodic-io-l1-top-of-book-api-openapi.yml
  format: yaml
  label: Aperiodic L1 (Top of Book) API
  slug: aperiodic-io-l1-top-of-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-l1-top-of-book-api-openapi.yml
- filename: aperiodic-io-l2-order-book-api-openapi.yml
  format: yaml
  label: Aperiodic L2 (Order Book) API
  slug: aperiodic-io-l2-order-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-l2-order-book-api-openapi.yml
- filename: aperiodic-io-market-data-api-openapi.yml
  format: yaml
  label: Aperiodic Market Data API
  slug: aperiodic-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-market-data-api-openapi.yml
- filename: aperiodic-io-metadata-api-openapi.yml
  format: yaml
  label: Aperiodic Metadata API
  slug: aperiodic-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-metadata-api-openapi.yml
- filename: aperiodic-io-trades-api-openapi.yml
  format: yaml
  label: Aperiodic Trades API
  slug: aperiodic-io-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-trades-api-openapi.yml
consequence_counts:
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Aperiodic Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Aperiodic exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aperiodic
provider_slug: aperiodic-io
slug: aperiodic-io-agentic-access
source_filename: aperiodic-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/aperiodic-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /metadata/catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/symbols\n  method: get\n  operationId: getSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/flow\n  method: get\n  operationId: getFlowData\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/trade_size\n  method: get\n  operationId: getTradeSizeData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/range\n  method: get\n  operationId: getRangeData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/impact\n  method: get\n  operationId: getImpactData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/updownticks\n  method: get\n  operationId: getUpDownTicksData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /data/run_structure\n  method: get\n  operationId: getRunStructureData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/returns\n  method: get\n  operationId: getReturnsData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/slippage\n  method: get\n  operationId: getSlippageData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/basis\n  method: get\n  operationId: getBasisData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/funding\n  method: get\n  operationId: getFundingData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/open_interest\n  method: get\n  operationId: getOpenInterestData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/derivative_price\n  method: get\n  operationId: getDerivativePriceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/ohlcv\n  method: get\n  operationId: getOhlcvData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/vtwap\n  method: get\n  operationId: getVtwapData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/l1_price\n  method: get\n  operationId:\
  \ getL1PriceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/l1_imbalance\n  method: get\n  operationId: getL1ImbalanceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/l1_liquidity\n  method: get\n  operationId: getL1LiquidityData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/l2_imbalance\n  method: get\n  operationId: getL2ImbalanceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/l2_liquidity\n  method: get\n  operationId: getL2LiquidityData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/flow_indices\n  method: get\n  operationId: getFlowIndicesData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/positioning\n  method: get\n  operationId: getPositioningData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aperiodic-io/agentic-access/aperiodic-io-agentic-access.yml
summary_line: 23 operations
tags:
- Company
- Market Data
- Cryptocurrency
- Tokenized Assets
- Derivatives
- Market Microstructure
- Financial Data
- MCP
---
