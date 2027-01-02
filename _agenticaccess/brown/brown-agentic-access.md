---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: brown-collections-api-openapi.yml
  format: yaml
  label: Brown University Collections API
  slug: brown-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-collections-api-openapi.yml
- filename: brown-discovery-api-openapi.yml
  format: yaml
  label: Brown University Discovery API
  slug: brown-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-discovery-api-openapi.yml
- filename: brown-iiif-image-api-openapi.yml
  format: yaml
  label: Brown University IIIF Image API
  slug: brown-iiif-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-iiif-image-api-openapi.yml
- filename: brown-iiif-presentation-api-openapi.yml
  format: yaml
  label: Brown University IIIF Presentation API
  slug: brown-iiif-presentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-iiif-presentation-api-openapi.yml
- filename: brown-items-api-openapi.yml
  format: yaml
  label: Brown University Items API
  slug: brown-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-items-api-openapi.yml
- filename: brown-search-api-openapi.yml
  format: yaml
  label: Brown University Search API
  slug: brown-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-search-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Brown University Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Brown University exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Brown University
provider_slug: brown
slug: brown-agentic-access
source_filename: brown-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/brown-collections-api-openapi.yml, openapi/brown-discovery-api-openapi.yml,\n  openapi/brown-iiif-image-api-openapi.yml, openapi/brown-iiif-presentation-api-openapi.yml,\n  openapi/brown-items-api-openapi.yml, openapi/brown-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/collections/\n  method: get\n  operationId: listTopLevelCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/collections/{collection_id}/\n  method:\
  \ get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iiif/image/{pid}/info.json\n  method: get\n  operationId: getIiifImageInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iiif/image/{pid}/{region}/{size}/{rotation}/{quality}.{format}\n  method: get\n  operationId: getIiifImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iiif/presentation/{pid}/manifest.json\n  method: get\n  operationId: getIiifManifest\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/items/{pid}/\n  method: get\n  operationId: getItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/\n  method: get\n  operationId: searchRepository\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/brown/agentic-access/brown-agentic-access.yml
summary_line: 8 operations
tags:
- Education
- Higher Education
- University
- United States
- Ivy League
- Research
- Research Repository
- Digital Repository
- Library
- IIIF
- Identity Federation
- Course Catalog
- Research Computing
---
