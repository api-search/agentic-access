---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 6
api_specs:
- filename: baseten-chat-completions-api-openapi.yml
  format: yaml
  label: Baseten Chat Completions API
  slug: baseten-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-chat-completions-api-openapi.yml
- filename: baseten-messages-api-openapi.yml
  format: yaml
  label: Baseten Messages API
  slug: baseten-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-messages-api-openapi.yml
- filename: baseten-async-request-api-openapi.yml
  format: yaml
  label: Baseten Async Request API
  slug: baseten-async-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-async-request-api-openapi.yml
- filename: baseten-non-regional-api-openapi.yml
  format: yaml
  label: Baseten Non Regional API
  slug: baseten-non-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-non-regional-api-openapi.yml
- filename: baseten-regional-api-openapi.yml
  format: yaml
  label: Baseten Regional API
  slug: baseten-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-regional-api-openapi.yml
consequence_counts:
  physical: 12
  read: 6
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Baseten Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployment/{deployment_id}/async_predict
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployment/{deployment_id}/async_run_remote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployment/{deployment_id}/predict
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployment/{deployment_id}/run_remote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployment/{deployment_id}/wake
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /development/async_predict
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /development/async_run_remote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /development/predict
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /development/run_remote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /development/wake
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /environments/{env_name}/predict
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /environments/{env_name}/run_remote
operation_count: 34
overview: 'Baseten exposes 34 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 16 write, and 12 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Baseten
provider_slug: baseten
slug: baseten-agentic-access
source_filename: baseten-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/baseten-async-request-api-openapi.yml, openapi/baseten-chat-completions-api-openapi.yml,\n  openapi/baseten-messages-api-openapi.yml, openapi/baseten-non-regional-api-openapi.yml, openapi/baseten-regional-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 6\n    acting: 28\n  by_consequence:\n    read: 6\n    write: 16\n    physical: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /async_request/{request_id}\n  method: get\n  operationId: getAsyncRequestStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /async_request/{request_id}\n\
  \  method: delete\n  operationId: cancelAsyncRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /production/predict\n  method: post\n  operationId: predictProduction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /development/predict\n  method: post\n  operationId: predictDevelopment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments/{env_name}/predict\n  method: post\n  operationId: predict\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployment/{deployment_id}/predict\n  method: post\n  operationId: predictDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /production/run_remote\n  method: post\n  operationId: runRemoteProduction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /development/run_remote\n  method: post\n  operationId: runRemoteDevelopment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments/{env_name}/run_remote\n  method: post\n  operationId: runRemote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployment/{deployment_id}/run_remote\n  method: post\n  operationId: runRemoteDeployment\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /production/async_predict\n  method: post\n  operationId: asyncPredictProduction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /development/async_predict\n  method: post\n  operationId: asyncPredictDevelopment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments/{env_name}/async_predict\n  method: post\n  operationId: asyncPredict\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployment/{deployment_id}/async_predict\n  method: post\n  operationId: asyncPredictDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /production/async_run_remote\n  method: post\n  operationId: asyncRunRemoteProduction\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /development/async_run_remote\n  method: post\n  operationId: asyncRunRemoteDevelopment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments/{env_name}/async_run_remote\n  method: post\n  operationId: asyncRunRemote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /deployment/{deployment_id}/async_run_remote\n  method: post\n  operationId: asyncRunRemoteDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /production/async_queue_status\n  method: get\n  operationId: getAsyncQueueStatusProduction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /development/async_queue_status\n  method: get\n  operationId: getAsyncQueueStatusDevelopment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /environments/{env_name}/async_queue_status\n  method: get\n  operationId: getAsyncQueueStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployment/{deployment_id}/async_queue_status\n  method: get\n  operationId: getAsyncQueueStatusDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /production/wake\n  method: post\n  operationId: wakeProduction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /development/wake\n  method: post\n  operationId: wakeDevelopment\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environments/{env_name}/wake\n  method: post\n  operationId: wake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployment/{deployment_id}/wake\n  method: post\n  operationId: wakeDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /predict\n  method: post\n  operationId: predictRegional\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /run_remote\n  method: post\n  operationId: runRemoteRegional\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /async_predict\n  method: post\n  operationId: asyncPredictRegional\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /async_run_remote\n  method: post\n  operationId: asyncRunRemoteRegional\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /async_queue_status\n  method: get\n  operationId: getAsyncQueueStatusRegional\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wake\n  method: post\n  operationId: wakeRegional\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/baseten/agentic-access/baseten-agentic-access.yml
summary_line: 34 operations · 28 acting
tags:
- Artificial Intelligence
- Machine Learning
- Inference
- Deployment
- MLOps
- OpenAI-Compatible
- Anthropic Compatible
- Truss
---
