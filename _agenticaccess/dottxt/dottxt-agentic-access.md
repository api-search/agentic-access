---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 9
api_specs:
- filename: dottxt-models-api-openapi.yml
  format: yaml
  label: dottxt Models API
  slug: dottxt-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-models-api-openapi.yml
- filename: dottxt-batches-api-openapi.yml
  format: yaml
  label: dottxt Batches API
  slug: dottxt-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-batches-api-openapi.yml
- filename: dottxt-embeddings-api-openapi.yml
  format: yaml
  label: dottxt Embeddings API
  slug: dottxt-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-embeddings-api-openapi.yml
- filename: dottxt-files-api-openapi.yml
  format: yaml
  label: dottxt Files API
  slug: dottxt-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-files-api-openapi.yml
- filename: dottxt-responses-api-api-openapi.yml
  format: yaml
  label: dottxt Responses API
  slug: dottxt-responses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-responses-api-api-openapi.yml
- filename: dottxt-chat-completions-api-openapi.yml
  format: yaml
  label: dottxt Chat Completions API
  slug: dottxt-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-chat-completions-api-openapi.yml
consequence_counts:
  read: 9
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: dottxt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'dottxt exposes 19 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: dottxt
provider_slug: dottxt
slug: dottxt-agentic-access
source_filename: dottxt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/dottxt-batches-api-openapi.yml, openapi/dottxt-chat-completions-api-openapi.yml,\n  openapi/dottxt-embeddings-api-openapi.yml, openapi/dottxt-files-api-openapi.yml, openapi/dottxt-models-api-openapi.yml,\n  openapi/dottxt-responses-api-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 9\n    acting: 10\n  by_consequence:\n    read: 9\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /batches\n  method: get\n  operationId: list_batches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches\n  method: post\n\
  \  operationId: create_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{batch_id}\n  method: get\n  operationId: get_batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/{batch_id}\n  method: delete\n  operationId: delete_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{batch_id}/analytics\n  method: get\n  operationId: get_batch_analytics\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/{batch_id}/cancel\n  method: post\n  operationId: cancel_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{batch_id}/results\n  method: get\n  operationId: get_batch_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/{batch_id}/retry\n  method: post\n  operationId: retry_failed_batch_requests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{batch_id}/retry-requests\n  method: post\n  operationId: retry_specific_requests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embeddings\n  method: post\n  operationId: embeddings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files\n  method: get\n  operationId: list_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: post\n  operationId: upload_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{file_id}\n  method: get\n  operationId: get_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{file_id}\n  method: delete\n  operationId: delete_file\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{file_id}/content\n  method: get\n  operationId: get_file_content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{file_id}/cost-estimate\n  method: get\n  operationId: get_file_cost_estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /responses\n  method: post\n  operationId: create_response\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dottxt/agentic-access/dottxt-agentic-access.yml
summary_line: 19 operations · 10 acting
tags:
- Company
- Artificial Intelligence
- LLM
- Structured Outputs
- JSON Schema
- Machine Learning
- Developer Tools
- Constrained Decoding
- Inference
---
