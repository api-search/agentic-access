---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: ultimaps-com-account-api-openapi.yml
  format: yaml
  label: Ultimaps Account API
  slug: ultimaps-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-account-api-openapi.yml
- filename: ultimaps-com-catalog-api-openapi.yml
  format: yaml
  label: Ultimaps Catalog API
  slug: ultimaps-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-catalog-api-openapi.yml
- filename: ultimaps-com-renders-api-openapi.yml
  format: yaml
  label: Ultimaps Renders API
  slug: ultimaps-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-renders-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ultimaps Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Ultimaps exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ultimaps
provider_slug: ultimaps-com
slug: ultimaps-com-agentic-access
source_filename: ultimaps-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/ultimaps-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 1\n    connected: 9\n  by_consequence:\n    write: 1\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/renders\n  method: post\n  operationId: createRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/renders\n  method: get\n  operationId: createRenderKeyless\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps\n  method: get\n  operationId: listMaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{mapId}\n  method: get\n  operationId: getMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getOpenApiJson\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.yaml\n  method: get\n  operationId: getOpenApiYaml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schemas/render-request.json\n  method: get\n  operationId: getRenderRequestSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/render_map.json\n  method: get\n  operationId: getRenderMapTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ultimaps-com/agentic-access/ultimaps-com-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Mapping
- Data Visualization
- GIS
- Software-as-a-Service
- Free
---
