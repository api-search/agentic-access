---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: onlinestoredata-com-account-api-openapi.yml
  format: yaml
  label: OnlineStoreData Account API
  slug: onlinestoredata-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-account-api-openapi.yml
- filename: onlinestoredata-com-exports-api-openapi.yml
  format: yaml
  label: OnlineStoreData Exports API
  slug: onlinestoredata-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-exports-api-openapi.yml
- filename: onlinestoredata-com-facets-api-openapi.yml
  format: yaml
  label: OnlineStoreData Facets API
  slug: onlinestoredata-com-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-facets-api-openapi.yml
- filename: onlinestoredata-com-stores-api-openapi.yml
  format: yaml
  label: OnlineStoreData Stores API
  slug: onlinestoredata-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-stores-api-openapi.yml
- filename: onlinestoredata-com-usage-api-openapi.yml
  format: yaml
  label: OnlineStoreData Usage API
  slug: onlinestoredata-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-usage-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OnlineStoreData Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'OnlineStoreData exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OnlineStoreData
provider_slug: onlinestoredata-com
slug: onlinestoredata-com-agentic-access
source_filename: onlinestoredata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/onlinestoredata-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /stores\n  method: get\n  operationId: search_stores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores/count\n  method: get\n  operationId: count_stores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores/{domain}\n  method: get\n\
  \  operationId: get_store\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facets/{facet}\n  method: get\n  operationId: list_facets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports\n  method: post\n  operationId: create_store_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports/{id}\n  method: get\n  operationId: export_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{id}/download\n  method: get\n  operationId:\
  \ export_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/onlinestoredata-com/agentic-access/onlinestoredata-com-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Company
- Data
- Shopify
- E-Commerce
---
