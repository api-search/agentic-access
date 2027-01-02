---
acting_count: 0
action_class_counts:
  connected: 1
api_specs:
- filename: shaq-logistics-com-search-rates-api-openapi.yml
  format: yaml
  label: Shaq Logistics Search Rates API
  slug: shaq-logistics-com-search-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shaq-logistics-com/openapi/shaq-logistics-com-search-rates-api-openapi.yml
consequence_counts:
  read: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shaq Logistics Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 1
overview: 'Shaq Logistics exposes 1 API operation that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shaq Logistics
provider_slug: shaq-logistics-com
slug: shaq-logistics-com-agentic-access
source_filename: shaq-logistics-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shaq-logistics-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1\n  by_action_class:\n    connected: 1\n  by_consequence:\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/search-rates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shaq-logistics-com/agentic-access/shaq-logistics-com-agentic-access.yml
summary_line: 1 operation
tags:
- Logistics
- Freight
- Shipping
- Artificial Intelligence
- Global
---
