---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: whatsupin-ai-cities-json-api-openapi.yml
  format: yaml
  label: Whatsupin.ai Cities.json API
  slug: whatsupin-ai-cities-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsupin-ai/openapi/whatsupin-ai-cities-json-api-openapi.yml
- filename: whatsupin-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Whatsupin.ai Llms.txt API
  slug: whatsupin-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsupin-ai/openapi/whatsupin-ai-llms-txt-api-openapi.yml
- filename: whatsupin-ai-search-api-openapi.yml
  format: yaml
  label: Whatsupin.ai Search API
  slug: whatsupin-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsupin-ai/openapi/whatsupin-ai-search-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Whatsupin.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Whatsupin.ai exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Whatsupin.ai
provider_slug: whatsupin-ai
slug: whatsupin-ai-agentic-access
source_filename: whatsupin-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/whatsupin-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/search\n  method: get\n  operationId: searchAcrossCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cities.json\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/whatsupin-ai/agentic-access/whatsupin-ai-agentic-access.yml
summary_line: 3 operations
tags:
- Event
- Calendar
- AI Assistant
---
