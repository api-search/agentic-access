---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: tracer-decisions-api-openapi.yml
  format: yaml
  label: Tracer Decisions API
  slug: tracer-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-decisions-api-openapi.yml
- filename: tracer-models-api-openapi.yml
  format: yaml
  label: Tracer Models API
  slug: tracer-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-models-api-openapi.yml
- filename: tracer-privacy-api-openapi.yml
  format: yaml
  label: Tracer Privacy API
  slug: tracer-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-privacy-api-openapi.yml
- filename: tracer-sbrain-api-openapi.yml
  format: yaml
  label: Tracer Sbrain API
  slug: tracer-sbrain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-sbrain-api-openapi.yml
- filename: tracer-chat-completions-api-openapi.yml
  format: yaml
  label: Tracer Chat Completions API
  slug: tracer-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracer/openapi/tracer-chat-completions-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tracer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Tracer exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tracer
provider_slug: tracer
slug: tracer-agentic-access
source_filename: tracer-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tracer-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 2\n    acting: 4\n  by_consequence:\n    read: 2\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sbrain/public/model-library/detail\n  method: get\n  operationId: getPublicModelDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decisions\n  method: post\n  operationId: createDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /privacy/detect\n  method: post\n  operationId: piixDetect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /privacy/redact\n  method: post\n  operationId: piixRedact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tracer/agentic-access/tracer-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Large Language Models
- Knowledge Distillation
- Privacy
- OpenAI Compatible
- Research
---
