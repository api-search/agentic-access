---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: ia-asso-fr-associations-api-openapi.yml
  format: yaml
  label: IA-Asso.fr Associations API
  slug: ia-asso-fr-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ia-asso-fr/openapi/ia-asso-fr-associations-api-openapi.yml
- filename: ia-asso-fr-departements-api-openapi.yml
  format: yaml
  label: IA-Asso.fr Departements API
  slug: ia-asso-fr-departements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ia-asso-fr/openapi/ia-asso-fr-departements-api-openapi.yml
- filename: ia-asso-fr-search-api-openapi.yml
  format: yaml
  label: IA-Asso.fr Search API
  slug: ia-asso-fr-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ia-asso-fr/openapi/ia-asso-fr-search-api-openapi.yml
- filename: ia-asso-fr-stats-api-openapi.yml
  format: yaml
  label: IA-Asso.fr Stats API
  slug: ia-asso-fr-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ia-asso-fr/openapi/ia-asso-fr-stats-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IA-Asso.fr Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'IA-Asso.fr exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IA-Asso.fr
provider_slug: ia-asso-fr
slug: ia-asso-fr-agentic-access
source_filename: ia-asso-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ia-asso-fr-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: searchAssociations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/near-me\n  method: get\n  operationId: searchNearMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /associations/{id}\n  method: get\n  operationId: getAssociation\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /departements\n  method: get\n  operationId: listDepartements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/public\n  method: get\n  operationId: getPublicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/overview\n  method: get\n  operationId: getOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ia-asso-fr/agentic-access/ia-asso-fr-agentic-access.yml
summary_line: 6 operations
tags:
- Associations
- Directory
- French
- Open Data
- MCP
---
