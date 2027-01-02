---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: animica-dev-generations-api-openapi.yml
  format: yaml
  label: Animica Generations API
  slug: animica-dev-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-generations-api-openapi.yml
- filename: animica-dev-mkt-api-openapi.yml
  format: yaml
  label: Animica Mkt API
  slug: animica-dev-mkt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-mkt-api-openapi.yml
- filename: animica-dev-models-api-openapi.yml
  format: yaml
  label: Animica Models API
  slug: animica-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-models-api-openapi.yml
- filename: animica-dev-tiers-api-openapi.yml
  format: yaml
  label: Animica Tiers API
  slug: animica-dev-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-tiers-api-openapi.yml
- filename: animica-dev-chat-completions-api-openapi.yml
  format: yaml
  label: Animica Chat Completions API
  slug: animica-dev-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-chat-completions-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Animica Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Animica exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Animica
provider_slug: animica-dev
slug: animica-dev-agentic-access
source_filename: animica-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/animica-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mkt/v1/media/uploads\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mkt/v1/media/jobs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mkt/v1/media/jobs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mkt/v1/media/artifacts/{id}\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mkt/v1/media/capabilities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tiers\n  method: get\n  operationId: listTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{media_type}/generations\n  method: post\n  operationId: createMediaGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/animica-dev/agentic-access/animica-dev-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Blockchain
- Artificial Intelligence
- Inference
- MCP
- Cryptocurrency
- OpenAI-Compatible
---
