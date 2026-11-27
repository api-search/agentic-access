---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: getsliq-com-agents-api-openapi.yml
  format: yaml
  label: Sliq Agents API
  slug: getsliq-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsliq-com/openapi/getsliq-com-agents-api-openapi.yml
- filename: getsliq-com-people-api-openapi.yml
  format: yaml
  label: Sliq People API
  slug: getsliq-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getsliq-com/openapi/getsliq-com-people-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sliq Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Sliq exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sliq
provider_slug: getsliq-com
slug: getsliq-com-agentic-access
source_filename: getsliq-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getsliq-com-openapi.yml, openapi/getsliq_com.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/people\n  method: get\n  operationId: publicapi_api_list_people\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people\n  method: get\n  operationId: publicapi_api_list_people\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/{person_id}\n\
  \  method: get\n  operationId: publicapi_api_get_person\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/{person_id}/interactions\n  method: get\n  operationId: publicapi_api_get_interactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: get\n  operationId: publicapi_api_list_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getsliq-com/agentic-access/getsliq-com-agentic-access.yml
summary_line: 5 operations
tags:
- Outbound Sales
- Sales Outreach
---
