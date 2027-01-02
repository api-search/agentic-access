---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: sabli-app-match-api-openapi.yml
  format: yaml
  label: Sabli Match API
  slug: sabli-app-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabli-app/openapi/sabli-app-match-api-openapi.yml
- filename: sabli-app-minds-api-openapi.yml
  format: yaml
  label: Sabli Minds API
  slug: sabli-app-minds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabli-app/openapi/sabli-app-minds-api-openapi.yml
- filename: sabli-app-runs-api-openapi.yml
  format: yaml
  label: Sabli Runs API
  slug: sabli-app-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabli-app/openapi/sabli-app-runs-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sabli Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Sabli exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sabli
provider_slug: sabli-app
slug: sabli-app-agentic-access
source_filename: sabli-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/sabli-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /minds\n  method: get\n  operationId: listMinds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /minds/{mind}\n  method: get\n  operationId: getMind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match\n  method: post\n  operationId: matchMinds\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /minds/{mind}/consult\n  method: post\n  operationId: consult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /minds/{mind}/workflows/{workflow}\n  method: post\n  operationId: runWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /minds/{mind}/critique\n  method: post\n  operationId: critique\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/{run}/feedback\n  method: post\n  operationId: feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sabli-app/agentic-access/sabli-app-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Artificial Intelligence
- Marketplace
- Expert Advice
- MCP
- Software-as-a-Service
---
