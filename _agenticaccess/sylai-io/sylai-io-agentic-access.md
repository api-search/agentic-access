---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: sylai-io-guardrail-api-openapi.yml
  format: yaml
  label: Syl Guardian Guardrail API
  slug: sylai-io-guardrail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-guardrail-api-openapi.yml
- filename: sylai-io-ops-api-openapi.yml
  format: yaml
  label: Syl Guardian Ops API
  slug: sylai-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-ops-api-openapi.yml
- filename: sylai-io-uploads-api-openapi.yml
  format: yaml
  label: Syl Guardian Uploads API
  slug: sylai-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-uploads-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Syl Guardian Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Syl Guardian exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Syl Guardian
provider_slug: sylai-io
slug: sylai-io-agentic-access
source_filename: sylai-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/sylai-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 2\n    acting: 3\n  by_consequence:\n    read: 2\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guardrail/review\n  method: post\n  operationId: review_v1_guardrail_review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads\n  method: post\n  operationId: request_upload_v1_uploads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{dataset_id}\n  method: put\n  operationId: put_upload_v1_uploads__dataset_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{dataset_id}\n  method: get\n  operationId: get_upload_v1_uploads__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sylai-io/agentic-access/sylai-io-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Company
- Causal Inference
- AI Agents
- Guardrails
- MCP
- Advertising
- Analytics
---
