---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: cdldotguide-com-index-json-api-openapi.yml
  format: yaml
  label: CDL Waypoint Index.json API
  slug: cdldotguide-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdldotguide-com/openapi/cdldotguide-com-index-json-api-openapi.yml
- filename: cdldotguide-com-states-api-openapi.yml
  format: yaml
  label: CDL Waypoint States API
  slug: cdldotguide-com-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdldotguide-com/openapi/cdldotguide-com-states-api-openapi.yml
- filename: cdldotguide-com-states-json-api-openapi.yml
  format: yaml
  label: CDL Waypoint States.json API
  slug: cdldotguide-com-states-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdldotguide-com/openapi/cdldotguide-com-states-json-api-openapi.yml
- filename: cdldotguide-com-tools-json-api-openapi.yml
  format: yaml
  label: CDL Waypoint Tools.json API
  slug: cdldotguide-com-tools-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdldotguide-com/openapi/cdldotguide-com-tools-json-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CDL Waypoint Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'CDL Waypoint exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CDL Waypoint
provider_slug: cdldotguide-com
slug: cdldotguide-com-agentic-access
source_filename: cdldotguide-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/cdldotguide-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /index.json\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states.json\n  method: get\n  operationId: listStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states/{state}.json\n  method: get\n  operationId: getState\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states/{state}/clinics.json\n  method: get\n  operationId: listClinics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states/{state}/schools.json\n  method: get\n  operationId: listSchools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools.json\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cdldotguide-com/agentic-access/cdldotguide-com-agentic-access.yml
summary_line: 6 operations
tags:
- Transportation
- Licensing
- Education
- Data API
- United States
---
