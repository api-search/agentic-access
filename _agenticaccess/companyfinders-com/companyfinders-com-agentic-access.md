---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: companyfinders-com-balance-api-openapi.yml
  format: yaml
  label: Company Finders Balance API
  slug: companyfinders-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companyfinders-com/openapi/companyfinders-com-balance-api-openapi.yml
- filename: companyfinders-com-check-api-openapi.yml
  format: yaml
  label: Company Finders Check API
  slug: companyfinders-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companyfinders-com/openapi/companyfinders-com-check-api-openapi.yml
- filename: companyfinders-com-cities-api-openapi.yml
  format: yaml
  label: Company Finders Cities API
  slug: companyfinders-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companyfinders-com/openapi/companyfinders-com-cities-api-openapi.yml
- filename: companyfinders-com-count-api-openapi.yml
  format: yaml
  label: Company Finders Count API
  slug: companyfinders-com-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companyfinders-com/openapi/companyfinders-com-count-api-openapi.yml
- filename: companyfinders-com-lists-api-openapi.yml
  format: yaml
  label: Company Finders Lists API
  slug: companyfinders-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companyfinders-com/openapi/companyfinders-com-lists-api-openapi.yml
- filename: companyfinders-com-seo-api-openapi.yml
  format: yaml
  label: Company Finders Seo API
  slug: companyfinders-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companyfinders-com/openapi/companyfinders-com-seo-api-openapi.yml
- filename: companyfinders-com-types-api-openapi.yml
  format: yaml
  label: Company Finders Types API
  slug: companyfinders-com-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companyfinders-com/openapi/companyfinders-com-types-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Company Finders Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Company Finders exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Company Finders
provider_slug: companyfinders-com
slug: companyfinders-com-agentic-access
source_filename: companyfinders-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/companyfinders-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /count\n  method: get\n  operationId: count_businesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists\n  method: post\n  operationId: build_list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/{id}\n  method: get\n  operationId: get_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check\n  method: get\n  operationId: check_website\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seo/audits\n  method: post\n  operationId: start_seo_audit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seo/audits/{id}\n  method: get\n  operationId: get_seo_audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /types\n  method: get\n  operationId: list_business_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cities\n  method: get\n  operationId: find_cities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: get_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/companyfinders-com/agentic-access/companyfinders-com-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Business
- Data
- Lead Generation
- Marketing
---
