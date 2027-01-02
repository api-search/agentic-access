---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 12
api_specs:
- filename: tickerfacts-com-companies-api-openapi.yml
  format: yaml
  label: TickerFacts Companies API
  slug: tickerfacts-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-companies-api-openapi.yml
- filename: tickerfacts-com-counties-api-openapi.yml
  format: yaml
  label: TickerFacts Counties API
  slug: tickerfacts-com-counties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-counties-api-openapi.yml
- filename: tickerfacts-com-economy-api-openapi.yml
  format: yaml
  label: TickerFacts Economy API
  slug: tickerfacts-com-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-economy-api-openapi.yml
- filename: tickerfacts-com-evidence-api-openapi.yml
  format: yaml
  label: TickerFacts Evidence API
  slug: tickerfacts-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-evidence-api-openapi.yml
- filename: tickerfacts-com-feedback-api-openapi.yml
  format: yaml
  label: TickerFacts Feedback API
  slug: tickerfacts-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-feedback-api-openapi.yml
- filename: tickerfacts-com-keys-api-openapi.yml
  format: yaml
  label: TickerFacts Keys API
  slug: tickerfacts-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-keys-api-openapi.yml
- filename: tickerfacts-com-refresh-api-openapi.yml
  format: yaml
  label: TickerFacts Refresh API
  slug: tickerfacts-com-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-refresh-api-openapi.yml
- filename: tickerfacts-com-research-api-openapi.yml
  format: yaml
  label: TickerFacts Research API
  slug: tickerfacts-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-research-api-openapi.yml
- filename: tickerfacts-com-screen-api-openapi.yml
  format: yaml
  label: TickerFacts Screen API
  slug: tickerfacts-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-screen-api-openapi.yml
- filename: tickerfacts-com-search-api-openapi.yml
  format: yaml
  label: TickerFacts Search API
  slug: tickerfacts-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-search-api-openapi.yml
- filename: tickerfacts-com-valuation-api-openapi.yml
  format: yaml
  label: TickerFacts Valuation API
  slug: tickerfacts-com-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-valuation-api-openapi.yml
- filename: tickerfacts-com-watchlist-api-openapi.yml
  format: yaml
  label: TickerFacts Watchlist API
  slug: tickerfacts-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-watchlist-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TickerFacts Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/feedback
operation_count: 14
overview: 'TickerFacts exposes 14 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TickerFacts
provider_slug: tickerfacts-com
slug: tickerfacts-com-agentic-access
source_filename: tickerfacts-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tickerfacts-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 12\n    acting: 2\n  by_consequence:\n    read: 12\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/companies\n  method: get\n  operationId: getFundamentalsBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{ticker}\n  method: get\n  operationId: getFundamentals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/counties\n  method: get\n  operationId: getCountyAtlas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/counties/{county}\n  method: get\n  operationId: getCountyContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/economy\n  method: get\n  operationId: getEconomicContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence/{ticker}\n  method: get\n  operationId: getCompanyEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys\n  method: post\n  operationId: requestApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/refresh\n  method: get\n  operationId: getRefreshStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/{ticker}\n  method: get\n  operationId: getCompanyResearch\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screen\n  method: get\n  operationId: screenCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/valuation/{ticker}\n  method: get\n  operationId: getCashflowInputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/watchlist\n  method: get\n  operationId: getWatchlistSummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tickerfacts-com/agentic-access/tickerfacts-com-agentic-access.yml
summary_line: 14 operations · 2 acting
tags:
- Finance
- SEC
- Fundamentals
- Data
- Company
---
