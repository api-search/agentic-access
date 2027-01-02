---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: dwellsy-address-api-openapi.yml
  format: yaml
  label: Dwellsy Address API
  slug: dwellsy-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-address-api-openapi.yml
- filename: dwellsy-history-api-openapi.yml
  format: yaml
  label: Dwellsy History API
  slug: dwellsy-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-history-api-openapi.yml
- filename: dwellsy-pricing-api-openapi.yml
  format: yaml
  label: Dwellsy Pricing API
  slug: dwellsy-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-pricing-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dwellsy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Dwellsy exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dwellsy
provider_slug: dwellsy
slug: dwellsy-agentic-access
source_filename: dwellsy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-28'\nmethod: generated\nsource: openapi/dwellsy-dashboard-api-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /address/find\n  method: post\n  operationId: 66367c119d450f5cdc4a61104553a922\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: 8d9c71a01ce7b267eeabf87fbea1e764\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing/{price}\n\
  \  method: get\n  operationId: c0ec1a6804b1ed7b676d4dcd282c7e25\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: 0485aaaaf51895b201f4b7fd9db076ff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dwellsy/agentic-access/dwellsy-agentic-access.yml
summary_line: 4 operations
tags:
- Company
---
