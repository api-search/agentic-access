---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: corporary-com-change-api-openapi.yml
  format: yaml
  label: corporary Change API
  slug: corporary-com-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corporary-com/openapi/corporary-com-change-api-openapi.yml
- filename: corporary-com-company-api-openapi.yml
  format: yaml
  label: corporary Company API
  slug: corporary-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corporary-com/openapi/corporary-com-company-api-openapi.yml
- filename: corporary-com-search-api-openapi.yml
  format: yaml
  label: corporary Search API
  slug: corporary-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corporary-com/openapi/corporary-com-search-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: corporary Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'corporary exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: corporary
provider_slug: corporary-com
slug: corporary-com-agentic-access
source_filename: corporary-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/corporary-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /changes\n  method: get\n  operationId: v1.changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fr/companies/{registryId}\n  method: get\n  operationId: v1.company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fr/companies/{registryId}/establishments\n  method: get\n \
  \ operationId: v1.company.establishments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fr/companies/{registryId}/officers\n  method: get\n  operationId: v1.company.officers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fr/companies/{registryId}/finances\n  method: get\n  operationId: v1.company.finances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fr/companies/{registryId}/announcements\n  method: get\n  operationId: v1.company.announcements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fr/companies/{registryId}/attachments\n  method: get\n  operationId:\
  \ v1.company.attachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fr/companies/{registryId}/scores\n  method: get\n  operationId: v1.company.scores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: v1.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/corporary-com/agentic-access/corporary-com-agentic-access.yml
summary_line: 9 operations
tags:
- Company
- Company Data
- Business Registry
- France
- Financial Data
- Legal Announcements
- MCP
- Open Data
---
