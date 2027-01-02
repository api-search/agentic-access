---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: menorprecohoje-com-br-discovery-api-openapi.yml
  format: yaml
  label: Menor Preço Hoje Discovery API
  slug: menorprecohoje-com-br-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/menorprecohoje-com-br/openapi/menorprecohoje-com-br-discovery-api-openapi.yml
- filename: menorprecohoje-com-br-markets-api-openapi.yml
  format: yaml
  label: Menor Preço Hoje Markets API
  slug: menorprecohoje-com-br-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/menorprecohoje-com-br/openapi/menorprecohoje-com-br-markets-api-openapi.yml
- filename: menorprecohoje-com-br-offers-api-openapi.yml
  format: yaml
  label: Menor Preço Hoje Offers API
  slug: menorprecohoje-com-br-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/menorprecohoje-com-br/openapi/menorprecohoje-com-br-offers-api-openapi.yml
- filename: menorprecohoje-com-br-temporal-api-openapi.yml
  format: yaml
  label: Menor Preço Hoje Temporal API
  slug: menorprecohoje-com-br-temporal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/menorprecohoje-com-br/openapi/menorprecohoje-com-br-temporal-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Menor Preço Hoje Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Menor Preço Hoje exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Menor Preço Hoje
provider_slug: menorprecohoje-com-br
slug: menorprecohoje-com-br-agentic-access
source_filename: menorprecohoje-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/menorprecohoje-com-br-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /best-price\n  method: get\n  operationId: getBestPrice\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compareOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets\n  method: get\n  operationId: listMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /top30\n  method: get\n  operationId: getTop30\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /future\n  method: get\n\
  \  operationId: getFutureOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edge-status\n  method: get\n  operationId: getEdgeStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/menorprecohoje-com-br/agentic-access/menorprecohoje-com-br-agentic-access.yml
summary_line: 10 operations
tags:
- Price Comparison
- Brazilian
- Retail Tech
- Consumer Platform
---
