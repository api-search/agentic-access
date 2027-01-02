---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: selector-labs-api-openapi.yml
  format: yaml
  label: Selector Labs API
  slug: selector-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selector/openapi/selector-labs-api-openapi.yml
- filename: selector-limits-api-openapi.yml
  format: yaml
  label: Selector Limits API
  slug: selector-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selector/openapi/selector-limits-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Selector Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Selector exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Selector
provider_slug: selector
slug: selector-agentic-access
source_filename: selector-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/selector-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    write: 3\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/labs\n  method: post\n  operationId: spawn_v1_labs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/labs\n  method: get\n  operationId: list_labs_v1_labs_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/labs/{lab_name}\n  method: get\n  operationId: get_lab_v1_labs__lab_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/labs/{lab_name}\n  method: delete\n  operationId: destroy_lab_v1_labs__lab_name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/labs/{lab_name}/rematerialize\n  method: post\n  operationId: rematerialize_v1_labs__lab_name__rematerialize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/limits\n  method: get\n  operationId: limits_v1_limits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/selector/agentic-access/selector-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Networks
- Observability
- Artificial Intelligence
- AIOps
- Automation
- Company
---
