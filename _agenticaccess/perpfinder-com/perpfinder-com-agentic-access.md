---
acting_count: 0
action_class_counts:
  connected: 26
api_specs:
- filename: perpfinder-com-costs-api-openapi.yml
  format: yaml
  label: PerpFinder Costs API
  slug: perpfinder-com-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-costs-api-openapi.yml
- filename: perpfinder-com-fees-api-openapi.yml
  format: yaml
  label: PerpFinder Fees API
  slug: perpfinder-com-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-fees-api-openapi.yml
- filename: perpfinder-com-funding-api-openapi.yml
  format: yaml
  label: PerpFinder Funding API
  slug: perpfinder-com-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-funding-api-openapi.yml
- filename: perpfinder-com-liquidations-api-openapi.yml
  format: yaml
  label: PerpFinder Liquidations API
  slug: perpfinder-com-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-liquidations-api-openapi.yml
- filename: perpfinder-com-meta-api-openapi.yml
  format: yaml
  label: PerpFinder Meta API
  slug: perpfinder-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-meta-api-openapi.yml
- filename: perpfinder-com-mica-api-openapi.yml
  format: yaml
  label: PerpFinder Mi CA API
  slug: perpfinder-com-mica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-mica-api-openapi.yml
- filename: perpfinder-com-options-api-openapi.yml
  format: yaml
  label: PerpFinder Options API
  slug: perpfinder-com-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-options-api-openapi.yml
- filename: perpfinder-com-volume-api-openapi.yml
  format: yaml
  label: PerpFinder Volume API
  slug: perpfinder-com-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perpfinder-com/openapi/perpfinder-com-volume-api-openapi.yml
consequence_counts:
  read: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PerpFinder Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'PerpFinder exposes 26 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PerpFinder
provider_slug: perpfinder-com
slug: perpfinder-com-agentic-access
source_filename: perpfinder-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/perpfinder-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 26\n  by_consequence:\n    read: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /api/data/perps\n  method: get\n  operationId: getApiDataPerps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/slippage\n  method: get\n  operationId: getApiDataSlippage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/slippage-spot\n  method: get\n  operationId:\
  \ getApiDataSlippageSpot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/dex-enrichment\n  method: get\n  operationId: getApiDataDexEnrichment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/perps-chart\n  method: get\n  operationId: getApiDataPerpsChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/volume\n  method: get\n  operationId: getApiDataVolume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/open-interest\n  method: get\n  operationId: getApiDataOpenInterest\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/oi-long-short\n  method: get\n  operationId: getApiDataOiLongShort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/funding-rates\n  method: get\n  operationId: getApiDataFundingRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/fees\n  method: get\n  operationId: getApiDataFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/liquidations\n  method: get\n  operationId: getApiDataLiquidations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/data/liquidations-history\n  method: get\n  operationId: getApiDataLiquidationsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/options\n  method: get\n  operationId: getApiDataOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/options-history\n  method: get\n  operationId: getApiDataOptionsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/volume-quality\n  method: get\n  operationId: getApiDataVolumeQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/rwa-markets\n  method: get\n  operationId: getApiDataRwaMarkets\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/mica\n  method: get\n  operationId: getApiDataMica\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/premium\n  method: get\n  operationId: getApiDataPremium\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/fear-greed\n  method: get\n  operationId: getApiDataFearGreed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/funding-history\n  method: get\n  operationId: getApiDataFundingHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/funding-prediction-accuracy\n  method: get\n  operationId: getApiDataFundingPredictionAccuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/volume-quality-history\n  method: get\n  operationId: getApiDataVolumeQualityHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/volume-ranking\n  method: get\n  operationId: getApiDataVolumeRanking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/venue-history\n  method: get\n  operationId: getApiDataVenueHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/data/builder-fees\n  method: get\n  operationId: getApiDataBuilderFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/cost-history\n  method: get\n  operationId: getApiDataCostHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/perpfinder-com/agentic-access/perpfinder-com-agentic-access.yml
summary_line: 26 operations
tags:
- Cryptocurrency
- Derivatives
- Perpetual Futures
- Market Data
- Research
---
