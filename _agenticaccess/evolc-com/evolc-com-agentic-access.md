---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 10
api_specs:
- filename: evolc-com-accounts-api-openapi.yml
  format: yaml
  label: Evolc Accounts API
  slug: evolc-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-accounts-api-openapi.yml
- filename: evolc-com-companies-api-openapi.yml
  format: yaml
  label: Evolc Companies API
  slug: evolc-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-companies-api-openapi.yml
- filename: evolc-com-moves-api-openapi.yml
  format: yaml
  label: Evolc Moves API
  slug: evolc-com-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-moves-api-openapi.yml
- filename: evolc-com-searches-api-openapi.yml
  format: yaml
  label: Evolc Searches API
  slug: evolc-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-searches-api-openapi.yml
- filename: evolc-com-signals-api-openapi.yml
  format: yaml
  label: Evolc Signals API
  slug: evolc-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-signals-api-openapi.yml
consequence_counts:
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Evolc Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Evolc exposes 12 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Evolc
provider_slug: evolc-com
slug: evolc-com-agentic-access
source_filename: evolc-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/companies-evolc-openapi.json, openapi/jobs-evolc-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 10\n    acting: 2\n  by_consequence:\n    read: 10\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/signals\n  method: get\n  operationId: searchSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/moves\n  method: get\n  operationId: searchMoves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/v1/companies/{slug}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: getCompanyByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts\n  method: post\n  operationId: checkAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/searches\n  method: get\n  operationId: listSavedSearches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/v1/signals\n  method: get\n  operationId: searchSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/moves\n  method: get\n  operationId: searchMoves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{slug}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: getCompanyByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts\n  method: post\n  operationId: checkAccounts\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/searches\n  method: get\n  operationId: listSavedSearches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/evolc-com/agentic-access/evolc-com-agentic-access.yml
summary_line: 12 operations · 2 acting
tags:
- Company Search
- B2B Sales
- Business Signals
- Hiring Data
- Funding Data
- Public Tenders
- API
- Plugins
---
