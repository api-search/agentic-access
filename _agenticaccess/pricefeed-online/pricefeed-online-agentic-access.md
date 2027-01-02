---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: pricefeed-online-catalog-api-openapi.yml
  format: yaml
  label: PriceFeed Catalog API
  slug: pricefeed-online-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-catalog-api-openapi.yml
- filename: pricefeed-online-cryptocompare-compatible-api-openapi.yml
  format: yaml
  label: PriceFeed Crypto Compare Compatible API
  slug: pricefeed-online-cryptocompare-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-cryptocompare-compatible-api-openapi.yml
- filename: pricefeed-online-data-quality-api-openapi.yml
  format: yaml
  label: PriceFeed Data quality API
  slug: pricefeed-online-data-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-data-quality-api-openapi.yml
- filename: pricefeed-online-rates-api-openapi.yml
  format: yaml
  label: PriceFeed Rates API
  slug: pricefeed-online-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-rates-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PriceFeed Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'PriceFeed exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PriceFeed
provider_slug: pricefeed-online
slug: pricefeed-online-agentic-access
source_filename: pricefeed-online-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pricefeed-online-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/rates/latest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates/convert\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates/history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates/breakdown\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates/sources\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/assets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pairs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /data/price\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/pricemulti\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/pricemultifull\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pricefeed-online/agentic-access/pricefeed-online-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Cryptocurrency
- Fiat
- Price Data
---
