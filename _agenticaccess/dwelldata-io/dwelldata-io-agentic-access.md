---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: dwelldata-io-auctions-api-openapi.yml
  format: yaml
  label: DwellData Auctions API
  slug: dwelldata-io-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-auctions-api-openapi.yml
- filename: dwelldata-io-deals-api-openapi.yml
  format: yaml
  label: DwellData Deals API
  slug: dwelldata-io-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-deals-api-openapi.yml
- filename: dwelldata-io-leads-api-openapi.yml
  format: yaml
  label: DwellData Leads API
  slug: dwelldata-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-leads-api-openapi.yml
- filename: dwelldata-io-lookup-api-openapi.yml
  format: yaml
  label: DwellData Lookup API
  slug: dwelldata-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-lookup-api-openapi.yml
- filename: dwelldata-io-meta-api-openapi.yml
  format: yaml
  label: DwellData Meta API
  slug: dwelldata-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-meta-api-openapi.yml
- filename: dwelldata-io-signals-api-openapi.yml
  format: yaml
  label: DwellData Signals API
  slug: dwelldata-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-signals-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DwellData Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'DwellData exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DwellData
provider_slug: dwelldata-io
slug: dwelldata-io-agentic-access
source_filename: dwelldata-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/dwelldata-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/meta\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals/ids\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lookup\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals/basic\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals/hot\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/signals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auctions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/leads\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/leads/exclusive\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deals/{id}/report\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dwelldata-io/agentic-access/dwelldata-io-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Real Estate
- Multifamily
- Property Data
- x402
- Agentic Payments
- MCP
- Foreclosures
- Leads
---
