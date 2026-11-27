---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 10
api_specs:
- filename: ohmyfin-ai-companysearch-api-openapi.yml
  format: yaml
  label: Ohmyfin Company Search API
  slug: ohmyfin-ai-companysearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohmyfin-ai/openapi/ohmyfin-ai-companysearch-api-openapi.yml
- filename: ohmyfin-ai-reference-api-openapi.yml
  format: yaml
  label: Ohmyfin Reference API
  slug: ohmyfin-ai-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohmyfin-ai/openapi/ohmyfin-ai-reference-api-openapi.yml
- filename: ohmyfin-ai-sanctions-api-openapi.yml
  format: yaml
  label: Ohmyfin Sanctions API
  slug: ohmyfin-ai-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohmyfin-ai/openapi/ohmyfin-ai-sanctions-api-openapi.yml
- filename: ohmyfin-ai-tradecheck-api-openapi.yml
  format: yaml
  label: Ohmyfin Trade Check API
  slug: ohmyfin-ai-tradecheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohmyfin-ai/openapi/ohmyfin-ai-tradecheck-api-openapi.yml
- filename: ohmyfin-ai-treasury-api-openapi.yml
  format: yaml
  label: Ohmyfin Treasury API
  slug: ohmyfin-ai-treasury-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohmyfin-ai/openapi/ohmyfin-ai-treasury-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ohmyfin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v5/trade/check
operation_count: 13
overview: 'Ohmyfin exposes 13 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ohmyfin
provider_slug: ohmyfin-ai
slug: ohmyfin-ai-agentic-access
source_filename: ohmyfin-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/ohmyfin-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 10\n    acting: 3\n  by_consequence:\n    read: 10\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v4/banks\n  method: get\n  operationId: searchBanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/sanctions/screen\n  method: post\n  operationId: sanctionsScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/sanctions/screen/bulk\n  method: post\n  operationId: sanctionsScreenBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v5/sanctions/screen/batch/{batch_id}/rows/{row_index}\n  method: get\n  operationId: sanctionsScreenBatchRow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/sanctions/lists\n  method: get\n  operationId: sanctionsLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/sanctions/entity/{entityId}\n\
  \  method: get\n  operationId: sanctionsEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/country/{code}/profile\n  method: get\n  operationId: countryProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/fx/rates\n  method: get\n  operationId: fxRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/fx/history\n  method: get\n  operationId: fxRateHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/fx/pairs\n  method: get\n  operationId: fxPairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/company-search/registers/search\n  method: get\n  operationId: registerSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/company-search/registers/companies/GB/{number}\n  method: get\n  operationId: registerCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/trade/check\n  method: post\n  operationId: tradeCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ohmyfin-ai/agentic-access/ohmyfin-ai-agentic-access.yml
summary_line: 13 operations · 3 acting
tags:
- Payments
- Treasury
- Cross-Border Payments
- Sanctions Screening
- Correspondent Banking
- Financial Institutions
---
