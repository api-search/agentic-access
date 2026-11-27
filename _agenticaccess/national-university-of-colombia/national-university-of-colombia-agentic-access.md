---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: national-university-of-colombia-oai-pmh-api-openapi.yml
  format: yaml
  label: National University of Colombia OAI-PMH API
  slug: national-university-of-colombia-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-university-of-colombia/openapi/national-university-of-colombia-oai-pmh-api-openapi.yml
- filename: national-university-of-colombia-rest-core-api-openapi.yml
  format: yaml
  label: National University of Colombia REST - Core API
  slug: national-university-of-colombia-rest-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-university-of-colombia/openapi/national-university-of-colombia-rest-core-api-openapi.yml
- filename: national-university-of-colombia-rest-discover-api-openapi.yml
  format: yaml
  label: National University of Colombia REST - Discover API
  slug: national-university-of-colombia-rest-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-university-of-colombia/openapi/national-university-of-colombia-rest-discover-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: National University of Colombia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'National University of Colombia exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: National University of Colombia
provider_slug: national-university-of-colombia
slug: national-university-of-colombia-agentic-access
source_filename: national-university-of-colombia-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/national-university-of-colombia-oai-pmh-api-openapi.yml, openapi/national-university-of-colombia-rest-core-api-openapi.yml,\n  openapi/national-university-of-colombia-rest-discover-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /oai\n  method: get\n  operationId: oaiRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oai/request\n  method: get\n  operationId: getOaiRequest\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/core/communities\n  method: get\n  operationId: listCommunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/core/communities/{uuid}\n  method: get\n  operationId: getCommunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/core/collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/core/collections/{uuid}\n  method:\
  \ get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/discover/search/objects\n  method: get\n  operationId: searchObjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/national-university-of-colombia/agentic-access/national-university-of-colombia-agentic-access.yml
summary_line: 8 operations
tags:
- Education
- Higher Education
- University
- Public Research University
- Colombia
- Latin America
- Open Data
- Institutional Repository
- Research Data
- Scholarly Publishing
- Library
- OAI-PMH
---
