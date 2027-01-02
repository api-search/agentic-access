---
acting_count: 0
action_class_counts:
  connected: 2
api_specs:
- filename: cars4me-ru-openapi.json
  format: json
  label: Cars4Me Read-Only API
  slug: cars4me-read-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cars4me-ru/openapi/cars4me-ru-openapi.json
consequence_counts:
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cars4Me Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'Cars4Me exposes 2 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cars4Me
provider_slug: cars4me-ru
slug: cars4me-ru-agentic-access
source_filename: cars4me-ru-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/cars4me-ru-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 2\n  by_consequence:\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /wp-json/c4m/v1/catalog\n  method: get\n  operationId: agentCatalogGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/c4m/v1/quote\n  method: get\n  operationId: agentQuoteGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cars4me-ru/agentic-access/cars4me-ru-agentic-access.yml
summary_line: 2 operations
tags:
- Company
- Car Rental
- Russia
- Irkutsk
- Self-Drive
---
