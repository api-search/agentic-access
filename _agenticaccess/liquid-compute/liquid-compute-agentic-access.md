---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: liquid-compute-custom-index-api-openapi.yml
  format: yaml
  label: Liquid Compute Custom Index API
  slug: liquid-compute-custom-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-custom-index-api-openapi.yml
- filename: liquid-compute-gpu-market-prices-api-openapi.yml
  format: yaml
  label: Liquid Compute GPU Market Prices API
  slug: liquid-compute-gpu-market-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-gpu-market-prices-api-openapi.yml
- filename: liquid-compute-health-api-openapi.yml
  format: yaml
  label: Liquid Compute Health API
  slug: liquid-compute-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-health-api-openapi.yml
- filename: liquid-compute-private-transactions-api-openapi.yml
  format: yaml
  label: Liquid Compute Private Transactions API
  slug: liquid-compute-private-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-private-transactions-api-openapi.yml
- filename: liquid-compute-reference-series-api-openapi.yml
  format: yaml
  label: Liquid Compute Reference Series API
  slug: liquid-compute-reference-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-reference-series-api-openapi.yml
- filename: liquid-compute-status-api-openapi.yml
  format: yaml
  label: Liquid Compute Status API
  slug: liquid-compute-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-status-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Liquid Compute Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Liquid Compute exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Liquid Compute
provider_slug: liquid-compute
slug: liquid-compute-agentic-access
source_filename: liquid-compute-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/liquid-compute-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-index/available\n  method: get\n  operationId: listCustomIndexSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-index/current\n  method: get\n  operationId:\
  \ getCurrentCustomIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-index/as-of\n  method: get\n  operationId: getCustomIndexAsOf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-index/commitment-pricing\n  method: get\n  operationId: getCommitmentCurve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-index/forward-curve\n  method: get\n  operationId: getLegacyCommitmentCurve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-index/history\n  method: get\n  operationId: getCustomIndexHistory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-index/reference\n  method: get\n  operationId: getCustomIndexReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gpu-prices/current\n  method: get\n  operationId: getCurrentGPUPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gpu-prices/history\n  method: get\n  operationId: getGPUPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gpu-prices/changes\n  method: get\n  operationId: getGPUPriceChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/status/freshness\n  method: get\n  operationId: getFreshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/private-transactions\n  method: get\n  operationId: listPrivateTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series\n  method: get\n  operationId: listReferenceSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series/history\n  method: get\n  operationId: getReferenceSeriesHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series/offers\n  method: get\n  operationId: getReferenceSeriesOffers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series/correlation\n  method: get\n  operationId: getReferenceSeriesCorrelation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/liquid-compute/agentic-access/liquid-compute-agentic-access.yml
summary_line: 17 operations
tags:
- Company
- GPU
- Compute
- Market Data
- Price Indices
- Financial Services
- Derivatives
- AI Infrastructure
---
