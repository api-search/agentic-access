---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: entityindex-ai-entities-api-openapi.yml
  format: yaml
  label: EntityIndex.ai Entities API
  slug: entityindex-ai-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entityindex-ai/openapi/entityindex-ai-entities-api-openapi.yml
- filename: entityindex-ai-index-api-openapi.yml
  format: yaml
  label: EntityIndex.ai Index API
  slug: entityindex-ai-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entityindex-ai/openapi/entityindex-ai-index-api-openapi.yml
- filename: entityindex-ai-mcp-api-openapi.yml
  format: yaml
  label: EntityIndex.ai MCP API
  slug: entityindex-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entityindex-ai/openapi/entityindex-ai-mcp-api-openapi.yml
- filename: entityindex-ai-restaurants-api-openapi.yml
  format: yaml
  label: EntityIndex.ai Restaurants API
  slug: entityindex-ai-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entityindex-ai/openapi/entityindex-ai-restaurants-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EntityIndex.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'EntityIndex.ai exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EntityIndex.ai
provider_slug: entityindex-ai
slug: entityindex-ai-agentic-access
source_filename: entityindex-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/entityindex-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/entities.json\n  method: get\n  operationId: getEntityIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verticals.json\n  method: get\n  operationId: listVerticals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schema/entity.json\n\
  \  method: get\n  operationId: getEntitySchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entities/{country}/{vertical}.json\n  method: get\n  operationId: listEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entities/{country}/{vertical}/{slug}.json\n  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callMcp\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/restaurants.json\n  method: get\n  operationId: listRestaurants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/restaurants/{slug}.json\n  method: get\n  operationId: getRestaurant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/restaurants\n  method: get\n  operationId: searchRestaurants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/entityindex-ai/agentic-access/entityindex-ai-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Hotels
- Restaurant
- OpenAPI
---
