---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: openswissdata-com-cantons-api-openapi.yml
  format: yaml
  label: Open Swiss Data Cantons API
  slug: openswissdata-com-cantons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openswissdata-com/openapi/openswissdata-com-cantons-api-openapi.yml
- filename: openswissdata-com-communes-api-openapi.yml
  format: yaml
  label: Open Swiss Data Communes API
  slug: openswissdata-com-communes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openswissdata-com/openapi/openswissdata-com-communes-api-openapi.yml
- filename: openswissdata-com-company-api-openapi.yml
  format: yaml
  label: Open Swiss Data Company API
  slug: openswissdata-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openswissdata-com/openapi/openswissdata-com-company-api-openapi.yml
- filename: openswissdata-com-datasets-api-openapi.yml
  format: yaml
  label: Open Swiss Data Datasets API
  slug: openswissdata-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openswissdata-com/openapi/openswissdata-com-datasets-api-openapi.yml
- filename: openswissdata-com-localities-api-openapi.yml
  format: yaml
  label: Open Swiss Data Localities API
  slug: openswissdata-com-localities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openswissdata-com/openapi/openswissdata-com-localities-api-openapi.yml
- filename: openswissdata-com-sources-api-openapi.yml
  format: yaml
  label: Open Swiss Data Sources API
  slug: openswissdata-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openswissdata-com/openapi/openswissdata-com-sources-api-openapi.yml
- filename: openswissdata-com-tariff-api-openapi.yml
  format: yaml
  label: Open Swiss Data Tariff API
  slug: openswissdata-com-tariff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openswissdata-com/openapi/openswissdata-com-tariff-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Open Swiss Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Open Swiss Data exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Swiss Data
provider_slug: openswissdata-com
slug: openswissdata-com-agentic-access
source_filename: openswissdata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openswissdata-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/company/{uid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/localities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/communes/{bfs_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sources\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cantons\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cantons/{abbr}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/tariff/{code}/at\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tariff/changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openswissdata-com/agentic-access/openswissdata-com-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Data
- Finance
- Switzerland
- Open Data
---
