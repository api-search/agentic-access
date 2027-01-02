---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: soldstack-dev-comps-api-openapi.yml
  format: yaml
  label: SoldStack Comps API
  slug: soldstack-dev-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldstack-dev/openapi/soldstack-dev-comps-api-openapi.yml
- filename: soldstack-dev-values-api-openapi.yml
  format: yaml
  label: SoldStack Values API
  slug: soldstack-dev-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldstack-dev/openapi/soldstack-dev-values-api-openapi.yml
consequence_counts:
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SoldStack Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'SoldStack exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SoldStack
provider_slug: soldstack-dev
slug: soldstack-dev-agentic-access
source_filename: soldstack-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/soldstack-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 2\n    acting: 1\n  by_consequence:\n    read: 2\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/sold\n  method: get\n  operationId: getSoldComps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verdict\n  method: get\n  operationId: getVerdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/value\n  method: post\n  operationId: valueDonationList\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/soldstack-dev/agentic-access/soldstack-dev-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Marketplace
- Fashion
- Resale
- Data
---
