---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: bwesglobal-com-openapi.yml
  format: yaml
  label: SeaPing Sea Route API
  slug: seaping-sea-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bwesglobal-com/openapi/bwesglobal-com-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SeaPing Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'SeaPing exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SeaPing
provider_slug: bwesglobal-com
slug: bwesglobal-com-agentic-access
source_filename: bwesglobal-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/bwesglobal-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /routes/v1/route\n  method: post\n  operationId: findRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes/v1/ports\n  method: get\n  operationId: searchPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes/v1/gateways\n  method: get\n  operationId: listGateways\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bwesglobal-com/agentic-access/bwesglobal-com-agentic-access.yml
summary_line: 4 operations
tags:
- Maritime
- Shipping
- Routing
- Logistics
- Geospatial
- MCP
- Voyage Planning
---
