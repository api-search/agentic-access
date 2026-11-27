---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: govgazette-com-documents-api-openapi.yml
  format: yaml
  label: GovGazette Documents API
  slug: govgazette-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-documents-api-openapi.yml
- filename: govgazette-com-exclusions-api-openapi.yml
  format: yaml
  label: GovGazette Exclusions API
  slug: govgazette-com-exclusions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-exclusions-api-openapi.yml
- filename: govgazette-com-freshness-api-openapi.yml
  format: yaml
  label: GovGazette Freshness API
  slug: govgazette-com-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-freshness-api-openapi.yml
- filename: govgazette-com-govgazette-api-openapi.yml
  format: yaml
  label: GovGazette Gov Gazette API
  slug: govgazette-com-govgazette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-govgazette-api-openapi.yml
- filename: govgazette-com-match-api-openapi.yml
  format: yaml
  label: GovGazette Match API
  slug: govgazette-com-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-match-api-openapi.yml
- filename: govgazette-com-opportunities-api-openapi.yml
  format: yaml
  label: GovGazette Opportunities API
  slug: govgazette-com-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-opportunities-api-openapi.yml
- filename: govgazette-com-records-api-openapi.yml
  format: yaml
  label: GovGazette Records API
  slug: govgazette-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-records-api-openapi.yml
- filename: govgazette-com-search-api-openapi.yml
  format: yaml
  label: GovGazette Search API
  slug: govgazette-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-search-api-openapi.yml
- filename: govgazette-com-status-api-openapi.yml
  format: yaml
  label: GovGazette Status API
  slug: govgazette-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govgazette-com/openapi/govgazette-com-status-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GovGazette Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'GovGazette exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GovGazette
provider_slug: govgazette-com
slug: govgazette-com-agentic-access
source_filename: govgazette-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/govgazette-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: get_api_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{collection}/{id}\n  method: get\n  operationId: get_api_v1_documents__collection___id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/exclusions/changes\n  method: get\n  operationId: get_api_v1_exclusions_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exclusions/check\n  method: post\n  operationId: post_api_v1_exclusions_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/exclusions/context\n  method: get\n  operationId: get_api_v1_exclusions_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exclusions/search\n  method: get\n  operationId: get_api_v1_exclusions_search\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/freshness\n  method: get\n  operationId: get_api_v1_freshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/match\n  method: get\n  operationId: get_api_v1_match\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/opportunities/research\n  method: get\n  operationId: get_api_v1_opportunities_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/opportunities/search\n  method: get\n  operationId: get_api_v1_opportunities_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/records/{collection}/{id}\n  method: get\n  operationId: get_api_v1_records__collection___id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: get_api_v1_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: get_api_v1_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/govgazette-com/agentic-access/govgazette-com-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- Company
- Government
- Procurement
- Contracts
- Data
---
