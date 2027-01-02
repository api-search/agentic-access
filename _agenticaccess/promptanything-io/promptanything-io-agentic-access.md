---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: promptanything-io-balance-api-openapi.yml
  format: yaml
  label: Prompt Anything Balance API
  slug: promptanything-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-balance-api-openapi.yml
- filename: promptanything-io-improve-api-openapi.yml
  format: yaml
  label: Prompt Anything Improve API
  slug: promptanything-io-improve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-improve-api-openapi.yml
- filename: promptanything-io-prompts-api-openapi.yml
  format: yaml
  label: Prompt Anything Prompts API
  slug: promptanything-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-prompts-api-openapi.yml
- filename: promptanything-io-runs-api-openapi.yml
  format: yaml
  label: Prompt Anything Runs API
  slug: promptanything-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-runs-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prompt Anything Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Prompt Anything exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prompt Anything
provider_slug: promptanything-io
slug: promptanything-io-agentic-access
source_filename: promptanything-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/promptanything-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 4\n    connected: 2\n  by_consequence:\n    write: 4\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /prompts\n  method: post\n  operationId: createPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/{run_id}/answers\n  method: post\n  operationId: answerQuestions\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /improve\n  method: post\n  operationId: improvePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /runs/{run_id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/{run_id}/blanks\n  method: post\n  operationId: fillBlanks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/promptanything-io/agentic-access/promptanything-io-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Company
- Prompt Engineering
- Artificial Intelligence
- Generative AI
- LLM
- MCP
- Productivity
- Webhook
---
