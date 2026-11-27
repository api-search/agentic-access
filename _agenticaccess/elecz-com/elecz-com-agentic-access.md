---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: elecz-com-go-api-openapi.yml
  format: yaml
  label: Elecz Go API
  slug: elecz-com-go-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elecz-com/openapi/elecz-com-go-api-openapi.yml
- filename: elecz-com-health-api-openapi.yml
  format: yaml
  label: Elecz Health API
  slug: elecz-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elecz-com/openapi/elecz-com-health-api-openapi.yml
- filename: elecz-com-signal-api-openapi.yml
  format: yaml
  label: Elecz Signal API
  slug: elecz-com-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elecz-com/openapi/elecz-com-signal-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Elecz Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Elecz exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elecz
provider_slug: elecz-com
slug: elecz-com-agentic-access
source_filename: elecz-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/elecz-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /signal/spot\n  method: get\n  operationId: getSpotPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal/cheapest-hours\n  method: get\n  operationId: getCheapestHours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal/contract\n  method: get\n  operationId: getContractComparison\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal\n  method: get\n  operationId: getFullSignal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /go/{provider}\n  method: get\n  operationId: goToProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/elecz-com/agentic-access/elecz-com-agentic-access.yml
summary_line: 6 operations
tags:
- Energy
- Artificial Intelligence
- Electricity
- Pricing
- Comparison
---
