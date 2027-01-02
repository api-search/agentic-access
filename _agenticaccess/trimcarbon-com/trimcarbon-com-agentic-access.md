---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: trimcarbon-com-account-api-openapi.yml
  format: yaml
  label: TrimCarbon Account API
  slug: trimcarbon-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimcarbon-com/openapi/trimcarbon-com-account-api-openapi.yml
- filename: trimcarbon-com-offsets-api-openapi.yml
  format: yaml
  label: TrimCarbon Offsets API
  slug: trimcarbon-com-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimcarbon-com/openapi/trimcarbon-com-offsets-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TrimCarbon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'TrimCarbon exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TrimCarbon
provider_slug: trimcarbon-com
slug: trimcarbon-com-agentic-access
source_filename: trimcarbon-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/trimcarbon-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 1\n    connected: 5\n  by_consequence:\n    write: 1\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /offsets\n  method: post\n  operationId: createOffset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /offsets\n  method: get\n  operationId: listOffsets\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offsets/{id}\n  method: get\n  operationId: getOffset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /impact\n  method: get\n  operationId: getImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trimcarbon-com/agentic-access/trimcarbon-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- Aviation
- Carbon Offset
- Pilot Tools
---
