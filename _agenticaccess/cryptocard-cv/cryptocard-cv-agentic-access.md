---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: cryptocard-cv-cards-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Cards API
  slug: cryptocard-cv-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-cards-api-openapi.yml
- filename: cryptocard-cv-cashback-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Cashback API
  slug: cryptocard-cv-cashback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-cashback-api-openapi.yml
- filename: cryptocard-cv-compare-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Compare API
  slug: cryptocard-cv-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-compare-api-openapi.yml
- filename: cryptocard-cv-countries-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Countries API
  slug: cryptocard-cv-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-countries-api-openapi.yml
- filename: cryptocard-cv-cryptocard-cv-api-api-openapi.yml
  format: yaml
  label: CryptoCard.cv CryptoCard.cv API
  slug: cryptocard-cv-cryptocard-cv-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-cryptocard-cv-api-api-openapi.yml
- filename: cryptocard-cv-data-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Data API
  slug: cryptocard-cv-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-data-api-openapi.yml
- filename: cryptocard-cv-updates-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Updates API
  slug: cryptocard-cv-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-updates-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CryptoCard.cv Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'CryptoCard.cv exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CryptoCard.cv
provider_slug: cryptocard-cv
slug: cryptocard-cv-agentic-access
source_filename: cryptocard-cv-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cryptocard-cv-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cards\n  method: get\n  operationId: listCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cards/{slug}\n  method: get\n  operationId: getCard\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cashback\n  method: get\n  operationId: rankByNetCashback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: get\n  operationId: compareCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries/{code}\n  method: get\n  operationId: getCountryEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/updates\n  method: get\n  operationId: listUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /data/cards.json\n  method: get\n  operationId: getCardsDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/updates.json\n  method: get\n  operationId: getUpdatesDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cryptocard-cv/agentic-access/cryptocard-cv-agentic-access.yml
summary_line: 9 operations
tags:
- Crypto Cards
- Cryptocurrency
- Payments
- Fintech
- Comparison
- Cashback
- Reviews
- Database
---
