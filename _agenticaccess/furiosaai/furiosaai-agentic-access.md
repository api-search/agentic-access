---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: furiosaai-predict.yaml
  format: yaml
  label: Predict API
  slug: predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/furiosaai/openapi/furiosaai-predict.yaml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FuriosaAI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'FuriosaAI exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FuriosaAI
provider_slug: furiosaai
slug: furiosaai-agentic-access
source_filename: furiosaai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/furiosaai-model_repository.yaml, openapi/furiosaai-predict.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 4\n    connected: 5\n  by_consequence:\n    write: 4\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/repository/index\n  method: post\n  operationId: post-v2-repository-index\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/repository/models/${MODEL_NAME}/load\n  method: post\n\
  \  operationId: post-v2-repository-models-$-MODEL_NAME-load\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/repository/models/${MODEL_NAME}/unload\n  method: post\n  operationId: post-v2-repository-models-$-MODEL_NAME-unload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/health/live\n  method: get\n  operationId: get-v2-health-live\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/health/ready\n  method:\
  \ get\n  operationId: get-v2-health-ready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/models/${MODEL_NAME}/versions/${MODEL_VERSION}/ready\n  method: get\n  operationId: get-v2-models-$-modelName-versions-$-modelVersion-ready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/\n  method: get\n  operationId: get-v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/models/${MODEL_NAME}/versions/${MODEL_VERSION}\n  method: get\n  operationId: get-v2-models-$-modelName-versions-$-modelVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/models/${MODEL_NAME}/versions/${MODEL_VERSION}/infer\n\
  \  method: post\n  operationId: post-v2-models-$-MODEL_NAME-versions-$-MODEL_VERSION-infer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/furiosaai/agentic-access/furiosaai-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Artificial Intelligence
- Hardware
- Inference
- Accelerator
- Sustainable
---
