---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: university-of-lausanne-projects-json-api-openapi.yml
  format: yaml
  label: SPICA Atlas Projects.json API
  slug: university-of-lausanne-projects-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-projects-json-api-openapi.yml
- filename: university-of-lausanne-projects-api-openapi.yml
  format: yaml
  label: SPICA Atlas Projects API
  slug: university-of-lausanne-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-projects-api-openapi.yml
- filename: university-of-lausanne-core-api-openapi.yml
  format: yaml
  label: IRIS Repository Core API (DSpace REST)
  slug: university-of-lausanne-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-core-api-openapi.yml
- filename: university-of-lausanne-discover-api-openapi.yml
  format: yaml
  label: IRIS Repository Discover API (DSpace Discovery)
  slug: university-of-lausanne-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-discover-api-openapi.yml
- filename: university-of-lausanne-iris-repository-dspace-rest-api-api-openapi.yml
  format: yaml
  label: IRIS Repository API root (DSpace REST)
  slug: university-of-lausanne-iris-repository-dspace-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-iris-repository-dspace-rest-api-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: University of Lausanne Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'University of Lausanne exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: University of Lausanne
provider_slug: university-of-lausanne
slug: university-of-lausanne-agentic-access
source_filename: university-of-lausanne-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/university-of-lausanne-core-api-openapi.yml, openapi/university-of-lausanne-discover-api-openapi.yml,\n  openapi/university-of-lausanne-iris-repository-dspace-rest-api-api-openapi.yml, openapi/university-of-lausanne-projects-api-openapi.yml,\n  openapi/university-of-lausanne-projects-json-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /core/communities\n  method: get\n  operationId: listCommunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /core/communities/{uuid}\n  method: get\n  operationId: getCommunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /core/collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discover/search/objects\n  method: get\n  operationId: searchObjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/query.json\n  method: get\n  operationId: queryProjects\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/get_file\n  method: get\n  operationId: downloadProjectFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects.json\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/university-of-lausanne/agentic-access/university-of-lausanne-agentic-access.yml
summary_line: 8 operations
tags:
- Education
- Higher Education
- University
- Switzerland
- Open Science
- Research Data
- Institutional Repository
- Research Repository
- Identity Federation
- OAI-PMH
- Course Catalog
- Research Computing
---
