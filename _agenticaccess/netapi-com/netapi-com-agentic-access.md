---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: netapi-com-free-datasets-api-openapi.yml
  format: yaml
  label: NetAPI Telecom Free Datasets API
  slug: netapi-com-free-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapi-com/openapi/netapi-com-free-datasets-api-openapi.yml
- filename: netapi-com-json-api-api-openapi.yml
  format: yaml
  label: NetAPI Telecom JSON API
  slug: netapi-com-json-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapi-com/openapi/netapi-com-json-api-api-openapi.yml
- filename: netapi-com-reference-api-openapi.yml
  format: yaml
  label: NetAPI Telecom Reference API
  slug: netapi-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapi-com/openapi/netapi-com-reference-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NetAPI Telecom Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'NetAPI Telecom exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NetAPI Telecom
provider_slug: netapi-com
slug: netapi-com-agentic-access
source_filename: netapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/netapi-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api2/\n  method: get\n  operationId: api2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-json/\n  method: get\n  operationId: apiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /netapi_top1mln.csv\n  method: get\n  operationId: top1m\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/netapi-com/agentic-access/netapi-com-agentic-access.yml
summary_line: 3 operations
tags:
- Domain Lists
- DNS Data
- WHOIS
- Threat Intelligence
- Data Feed
---
