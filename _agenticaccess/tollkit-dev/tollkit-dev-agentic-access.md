---
acting_count: 40
action_class_counts:
  acting: 40
  connected: 11
api_specs:
- filename: tollkit-dev-attestation-api-openapi.yml
  format: yaml
  label: Tollkit Attestation API
  slug: tollkit-dev-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-attestation-api-openapi.yml
- filename: tollkit-dev-extraction-api-openapi.yml
  format: yaml
  label: Tollkit Extraction API
  slug: tollkit-dev-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-extraction-api-openapi.yml
- filename: tollkit-dev-finance-api-openapi.yml
  format: yaml
  label: Tollkit Finance API
  slug: tollkit-dev-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-finance-api-openapi.yml
- filename: tollkit-dev-maps-api-openapi.yml
  format: yaml
  label: Tollkit Maps API
  slug: tollkit-dev-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-maps-api-openapi.yml
- filename: tollkit-dev-market-data-api-openapi.yml
  format: yaml
  label: Tollkit Market data API
  slug: tollkit-dev-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-market-data-api-openapi.yml
- filename: tollkit-dev-meta-api-openapi.yml
  format: yaml
  label: Tollkit Meta API
  slug: tollkit-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-meta-api-openapi.yml
- filename: tollkit-dev-network-api-openapi.yml
  format: yaml
  label: Tollkit Network API
  slug: tollkit-dev-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-network-api-openapi.yml
- filename: tollkit-dev-public-data-api-openapi.yml
  format: yaml
  label: Tollkit Public data API
  slug: tollkit-dev-public-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-public-data-api-openapi.yml
- filename: tollkit-dev-text-api-openapi.yml
  format: yaml
  label: Tollkit Text API
  slug: tollkit-dev-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-text-api-openapi.yml
- filename: tollkit-dev-travel-api-openapi.yml
  format: yaml
  label: Tollkit Travel API
  slug: tollkit-dev-travel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-travel-api-openapi.yml
- filename: tollkit-dev-weather-api-openapi.yml
  format: yaml
  label: Tollkit Weather API
  slug: tollkit-dev-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-weather-api-openapi.yml
- filename: tollkit-dev-web-api-openapi.yml
  format: yaml
  label: Tollkit Web API
  slug: tollkit-dev-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-web-api-openapi.yml
- filename: tollkit-dev-weigh-station-api-openapi.yml
  format: yaml
  label: Tollkit Weigh Station API
  slug: tollkit-dev-weigh-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-weigh-station-api-openapi.yml
- filename: tollkit-dev-on-chain-api-openapi.yml
  format: yaml
  label: Tollkit On Chain API
  slug: tollkit-dev-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollkit-dev/openapi/tollkit-dev-on-chain-api-openapi.yml
consequence_counts:
  physical: 3
  read: 11
  safety-critical: 1
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Tollkit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /airport/status
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chain/pretrade
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /extract/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /extract/batch
operation_count: 51
overview: 'Tollkit exposes 51 API operations that an AI agent could call, of which 40 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 36 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tollkit
provider_slug: tollkit-dev
slug: tollkit-dev-agentic-access
source_filename: tollkit-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tollkit-dev-api-openapi.json, openapi/tollkit-dev-attest-openapi.json, openapi/tollkit-dev-chain-openapi.json,\n  openapi/tollkit-dev-data-openapi.json, openapi/tollkit-dev-extract-openapi.json, openapi/tollkit-dev-web-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    acting: 40\n    connected: 11\n  by_consequence:\n    write: 36\n    physical: 3\n    read: 11\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /extract\n  method: post\n  operationId: extractProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/batch\n  method: post\n  operationId: extractProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check\n  method: get\n  operationId: checkService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weigh/prepare\n  method: post\n  operationId: weighPrepare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weigh/status\n  method: get\n  operationId: weighStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find\n  method: get\n  operationId: findService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview\n  method: get\n  operationId: previewExtract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attest\n  method: post\n  operationId: attestPage\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attest/verify\n  method: post\n  operationId: verifyAttestation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attest/signer\n  method: get\n  operationId: attestSigner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain/balance\n  method: post\n  operationId: walletBalance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/token\n  method: post\n  operationId: tokenInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/tx\n  method: post\n  operationId: transactionLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/price\n  method: post\n  operationId: tokenPrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/check\n  method: post\n  operationId: tokenCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/portfolio\n  method: post\n  operationId: walletPortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/pretrade\n  method: post\n  operationId: preTradeCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/news\n  method: post\n  operationId: cryptoNews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/perps\n  method: post\n  operationId: perpsMarket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/pulse\n  method: post\n  operationId: cryptoMarketPulse\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/history\n  method: post\n  operationId: cryptoPriceHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/xpulse\n  method: post\n  operationId: xPulse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sec/company\n  method:\
  \ post\n  operationId: secCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sec/financials\n  method: post\n  operationId: secFinancials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ip\n  method: post\n  operationId: ipLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weather\n\
  \  method: post\n  operationId: weatherForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fx\n  method: post\n  operationId: exchangeRate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/company\n  method: post\n  operationId: companySnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /data/diligence\n  method: post\n  operationId: companyDueDiligence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /airport/status\n  method: post\n  operationId: airportDelays\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /geocode\n  method: post\n  operationId: geocodeAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market/seller\n  method: post\n  operationId: x402SellerLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market/best\n  method: post\n  operationId: bestX402Tools\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market/dataset\n  method: post\n  operationId: x402MarketDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract\n  method: post\n  operationId: extractProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/batch\n  method: post\n  operationId: extractProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check\n  method: get\n  operationId: checkService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weigh/prepare\n  method: post\n  operationId: weighPrepare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weigh/status\n  method: get\n  operationId: weighStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find\n  method: get\n  operationId: findService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview\n  method: get\n  operationId: previewExtract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /read\n  method: post\n  operationId: readPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screenshot\n  method: post\n  operationId: screenshotPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: post\n  operationId: webSearch\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/read\n  method: post\n  operationId: searchAndRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/brief\n  method: post\n  operationId: pageBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/pages\n  method: post\n  operationId: readPages\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pdf\n  method: post\n  operationId: pdfToText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /summarize\n  method: post\n  operationId: summarizeText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tollkit-dev/agentic-access/tollkit-dev-agentic-access.yml
summary_line: 51 operations · 40 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Cryptocurrency
- Wallets
- Automation
- Payments
---
