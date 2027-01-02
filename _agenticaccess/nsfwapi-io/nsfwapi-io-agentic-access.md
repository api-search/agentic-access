---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: nsfwapi-io-balance-api-openapi.yml
  format: yaml
  label: NSFW API Balance API
  slug: nsfwapi-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsfwapi-io/openapi/nsfwapi-io-balance-api-openapi.yml
- filename: nsfwapi-io-files-api-openapi.yml
  format: yaml
  label: NSFW API Files API
  slug: nsfwapi-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsfwapi-io/openapi/nsfwapi-io-files-api-openapi.yml
- filename: nsfwapi-io-models-api-openapi.yml
  format: yaml
  label: NSFW API Models API
  slug: nsfwapi-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsfwapi-io/openapi/nsfwapi-io-models-api-openapi.yml
- filename: nsfwapi-io-tasks-api-openapi.yml
  format: yaml
  label: NSFW API Tasks API
  slug: nsfwapi-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsfwapi-io/openapi/nsfwapi-io-tasks-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NSFW API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'NSFW API exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NSFW API
provider_slug: nsfwapi-io
slug: nsfwapi-io-agentic-access
source_filename: nsfwapi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nsfwapi-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 3\n    connected: 7\n  by_consequence:\n    write: 3\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{id}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{id}\n  method: get\n  operationId: getFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{id}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nsfwapi-io/agentic-access/nsfwapi-io-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Image Generation
- Video Generation
- Generative AI
- MCP
- Media
---
