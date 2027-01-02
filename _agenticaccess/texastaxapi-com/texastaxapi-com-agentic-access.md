---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: texastaxapi-com-counties-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Counties API
  slug: texastaxapi-com-counties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-counties-api-openapi.yml
- filename: texastaxapi-com-lookup-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Lookup API
  slug: texastaxapi-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-lookup-api-openapi.yml
- filename: texastaxapi-com-meta-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Meta API
  slug: texastaxapi-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-meta-api-openapi.yml
- filename: texastaxapi-com-parcels-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Parcels API
  slug: texastaxapi-com-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-parcels-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TexasTaxAPI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'TexasTaxAPI exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TexasTaxAPI
provider_slug: texastaxapi-com
slug: texastaxapi-com-agentic-access
source_filename: texastaxapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/texastaxapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /lookup\n  method: get\n  operationId: lookup_address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parcels\n  method: get\n  operationId: search_owner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /counties/{fips}\n  method: get\n  operationId: get_county\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: get_openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/texastaxapi-com/agentic-access/texastaxapi-com-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Tax
- Property
- Texas
---
