---
acting_count: 0
action_class_counts:
  connected: 15
api_specs:
- filename: pops4-com-boards-api-openapi.yml
  format: yaml
  label: pops4-com Boards API
  slug: pops4-com-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pops4-com/openapi/pops4-com-boards-api-openapi.yml
- filename: pops4-com-companies-api-openapi.yml
  format: yaml
  label: pops4-com Companies API
  slug: pops4-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pops4-com/openapi/pops4-com-companies-api-openapi.yml
- filename: pops4-com-ledger-api-openapi.yml
  format: yaml
  label: pops4-com Ledger API
  slug: pops4-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pops4-com/openapi/pops4-com-ledger-api-openapi.yml
- filename: pops4-com-status-api-openapi.yml
  format: yaml
  label: pops4-com Status API
  slug: pops4-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pops4-com/openapi/pops4-com-status-api-openapi.yml
consequence_counts:
  read: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: pops4-com Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'pops4-com exposes 15 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: pops4-com
provider_slug: pops4-com
slug: pops4-com-agentic-access
source_filename: pops4-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/pops4-com-boards-api-openapi.yml, openapi/pops4-com-companies-api-openapi.yml,\n  openapi/pops4-com-ledger-api-openapi.yml, openapi/pops4-com-status-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 15\n  by_consequence:\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /all.json\n  method: get\n  operationId: listBoards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{board}.json\n  method: get\n  operationId: getBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{board}.csv\n  method: get\n  operationId: getBoardCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask.json\n  method: get\n  operationId: getCompanyCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cik}.json\n  method: get\n  operationId: getCompanyCardByCik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand/{ticker}.json\n  method: get\n  operationId: getBrandRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watch.json\n  method: get\n  operationId: watchCompany\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /etf/{ticker}.json\n  method: get\n  operationId: getEtfHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio.json\n  method: get\n  operationId: getPortfolioHealthByCik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio.json\n  method: post\n  operationId: getPortfolioHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scorecard.json\n  method: get\n  operationId: getForecastRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /board-test.json\n  method: get\n  operationId: getBoardTest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status.json\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engagement.json\n  method: get\n  operationId: getEngagement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fields.json\n  method: get\n  operationId: getFieldDictionary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pops4-com/agentic-access/pops4-com-agentic-access.yml
summary_line: 15 operations
tags:
- Company
- Wholesale
- Corporate Gifts
- Branding
- B2B
---
