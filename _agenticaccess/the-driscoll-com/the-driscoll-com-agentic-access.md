---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: the-driscoll-com-availability-api-openapi.yml
  format: yaml
  label: The Driscoll Availability API
  slug: the-driscoll-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-driscoll-com/openapi/the-driscoll-com-availability-api-openapi.yml
- filename: the-driscoll-com-discovery-api-openapi.yml
  format: yaml
  label: The Driscoll Discovery API
  slug: the-driscoll-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-driscoll-com/openapi/the-driscoll-com-discovery-api-openapi.yml
- filename: the-driscoll-com-knowledge-api-openapi.yml
  format: yaml
  label: The Driscoll Knowledge API
  slug: the-driscoll-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-driscoll-com/openapi/the-driscoll-com-knowledge-api-openapi.yml
- filename: the-driscoll-com-mcp-api-openapi.yml
  format: yaml
  label: The Driscoll MCP API
  slug: the-driscoll-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-driscoll-com/openapi/the-driscoll-com-mcp-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Driscoll Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'The Driscoll exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Driscoll
provider_slug: the-driscoll-com
slug: the-driscoll-com-agentic-access
source_filename: the-driscoll-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/the-driscoll-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /stay/availability.json\n  method: get\n  operationId: getTheDriscollAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/knowledge.json\n  method: get\n  operationId: getTheDriscollPublicKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /ai/knowledge.json\n  method: head\n  operationId: headTheDriscollPublicKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/knowledge/{sectionId}.json\n  method: get\n  operationId: getTheDriscollPublicKnowledgeSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/openapi.json\n  method: get\n  operationId: getTheDriscollPublicKnowledgeOpenAPI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getTheDriscollPublicAPIsOpenAPI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method:\
  \ head\n  operationId: headTheDriscollPublicAPIsOpenAPI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callTheDriscollPublicMCP\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: options\n  operationId: preflightTheDriscollPublicMCP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: rejectGetOnTheDriscollPublicMCP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/the-driscoll-com/agentic-access/the-driscoll-com-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Hospitality
- Accommodation
- Smart Home
- Family Heritage
- East Tamworth
---
