---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: topelevens-com-lists-api-openapi.yml
  format: yaml
  label: Top 11 Lists API
  slug: topelevens-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topelevens-com/openapi/topelevens-com-lists-api-openapi.yml
- filename: topelevens-com-recommend-api-openapi.yml
  format: yaml
  label: Top 11 Recommend API
  slug: topelevens-com-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topelevens-com/openapi/topelevens-com-recommend-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Top 11 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Top 11 exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Top 11
provider_slug: topelevens-com
slug: topelevens-com-agentic-access
source_filename: topelevens-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/topelevens-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /lists\n  method: get\n  operationId: listLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{slug}\n  method: get\n  operationId: getList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{slug}/{rank}\n  method: get\n  operationId: getEntry\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{slug}/md\n  method: get\n  operationId: getListMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{slug}/csv\n  method: get\n  operationId: getListCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{slug}/{rank}/md\n  method: get\n  operationId: getEntryMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{slug}/recommend\n  method: get\n  operationId: recommend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /recommend\n  method: get\n  operationId: recommendGlobal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/topelevens-com/agentic-access/topelevens-com-agentic-access.yml
summary_line: 8 operations
tags:
- Artificial Intelligence
- Rankings
- Data
- Transparency
- Automation
---
