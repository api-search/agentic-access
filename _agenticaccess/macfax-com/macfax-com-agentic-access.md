---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: macfax-com-alerts-api-openapi.yml
  format: yaml
  label: Macfax Alerts API
  slug: macfax-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-alerts-api-openapi.yml
- filename: macfax-com-briefs-api-openapi.yml
  format: yaml
  label: Macfax Briefs API
  slug: macfax-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-briefs-api-openapi.yml
- filename: macfax-com-check-listing-api-openapi.yml
  format: yaml
  label: Macfax Check Listing API
  slug: macfax-com-check-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-check-listing-api-openapi.yml
- filename: macfax-com-configs-api-openapi.yml
  format: yaml
  label: Macfax Configs API
  slug: macfax-com-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-configs-api-openapi.yml
- filename: macfax-com-keys-api-openapi.yml
  format: yaml
  label: Macfax Keys API
  slug: macfax-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-keys-api-openapi.yml
- filename: macfax-com-limits-api-openapi.yml
  format: yaml
  label: Macfax Limits API
  slug: macfax-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-limits-api-openapi.yml
- filename: macfax-com-listings-api-openapi.yml
  format: yaml
  label: Macfax Listings API
  slug: macfax-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-listings-api-openapi.yml
- filename: macfax-com-lookup-api-openapi.yml
  format: yaml
  label: Macfax Lookup API
  slug: macfax-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-lookup-api-openapi.yml
- filename: macfax-com-market-api-openapi.yml
  format: yaml
  label: Macfax Market API
  slug: macfax-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-market-api-openapi.yml
- filename: macfax-com-price-stats-api-openapi.yml
  format: yaml
  label: Macfax Price Stats API
  slug: macfax-com-price-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-price-stats-api-openapi.yml
- filename: macfax-com-reports-api-openapi.yml
  format: yaml
  label: Macfax Reports API
  slug: macfax-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-reports-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Macfax Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Macfax exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Macfax
provider_slug: macfax-com
slug: macfax-com-agentic-access
source_filename: macfax-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/macfax-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/lookup\n  method: get\n  operationId: lookup_mac_serial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/price-stats\n  method: get\n  operationId: get_mac_price_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market\n\
  \  method: get\n  operationId: get_mac_market_value\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings\n  method: get\n  operationId: search_mac_listings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check-listing\n  method: get\n  operationId: check_mac_listing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/{reportId}\n  method: get\n  operationId: get_mac_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts\n  method: post\n  operationId: create_mac_alert\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys\n  method: post\n  operationId: create_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/limits\n  method: get\n  operationId: get_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/configs/{config}\n  method: get\n  operationId: get_mac_config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/briefs/{month}\n  method: get\n  operationId: get_market_brief_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/macfax-com/agentic-access/macfax-com-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Apple
- Serial Lookup
- Device Verification
- Marketplace
- E-Commerce
---
