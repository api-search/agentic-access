---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 8
api_specs:
- filename: compoid-com-completions-api-openapi.yml
  format: yaml
  label: Compoid Completions API
  slug: compoid-com-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-completions-api-openapi.yml
- filename: compoid-com-detokenize-api-openapi.yml
  format: yaml
  label: Compoid Detokenize API
  slug: compoid-com-detokenize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-detokenize-api-openapi.yml
- filename: compoid-com-generative-scoring-api-openapi.yml
  format: yaml
  label: Compoid Generative Scoring API
  slug: compoid-com-generative-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-generative-scoring-api-openapi.yml
- filename: compoid-com-health-api-openapi.yml
  format: yaml
  label: Compoid Health API
  slug: compoid-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-health-api-openapi.yml
- filename: compoid-com-invocations-api-openapi.yml
  format: yaml
  label: Compoid Invocations API
  slug: compoid-com-invocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-invocations-api-openapi.yml
- filename: compoid-com-is-scaling-elastic-ep-api-openapi.yml
  format: yaml
  label: Compoid Is Scaling Elastic Ep API
  slug: compoid-com-is-scaling-elastic-ep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-is-scaling-elastic-ep-api-openapi.yml
- filename: compoid-com-kv-event-sources-api-openapi.yml
  format: yaml
  label: Compoid Kv Event Sources API
  slug: compoid-com-kv-event-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-kv-event-sources-api-openapi.yml
- filename: compoid-com-load-api-openapi.yml
  format: yaml
  label: Compoid Load API
  slug: compoid-com-load-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-load-api-openapi.yml
- filename: compoid-com-messages-api-openapi.yml
  format: yaml
  label: Compoid Messages API
  slug: compoid-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-messages-api-openapi.yml
- filename: compoid-com-metrics-api-openapi.yml
  format: yaml
  label: Compoid Metrics API
  slug: compoid-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-metrics-api-openapi.yml
- filename: compoid-com-models-api-openapi.yml
  format: yaml
  label: Compoid Models API
  slug: compoid-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-models-api-openapi.yml
- filename: compoid-com-ping-api-openapi.yml
  format: yaml
  label: Compoid Ping API
  slug: compoid-com-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-ping-api-openapi.yml
- filename: compoid-com-responses-api-openapi.yml
  format: yaml
  label: Compoid Responses API
  slug: compoid-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-responses-api-openapi.yml
- filename: compoid-com-scale-elastic-ep-api-openapi.yml
  format: yaml
  label: Compoid Scale Elastic Ep API
  slug: compoid-com-scale-elastic-ep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-scale-elastic-ep-api-openapi.yml
- filename: compoid-com-systemone-api-openapi.yml
  format: yaml
  label: Compoid Systemone API
  slug: compoid-com-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-systemone-api-openapi.yml
- filename: compoid-com-tokenize-api-openapi.yml
  format: yaml
  label: Compoid Tokenize API
  slug: compoid-com-tokenize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-tokenize-api-openapi.yml
- filename: compoid-com-version-api-openapi.yml
  format: yaml
  label: Compoid Version API
  slug: compoid-com-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-version-api-openapi.yml
- filename: compoid-com-chat-completions-api-openapi.yml
  format: yaml
  label: Compoid Chat Completions API
  slug: compoid-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compoid-com/openapi/compoid-com-chat-completions-api-openapi.yml
consequence_counts:
  read: 8
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Compoid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Compoid exposes 23 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Compoid
provider_slug: compoid-com
slug: compoid-com-agentic-access
source_filename: compoid-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/compoid-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 8\n    acting: 15\n  by_consequence:\n    read: 8\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /load\n  method: get\n  operationId: get_server_load_metrics_load_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /version\n  method: get\n  operationId: show_version_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kv_event_sources\n\
  \  method: get\n  operationId: kv_event_sources_kv_event_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: metrics_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokenize\n  method: post\n  operationId: tokenize_tokenize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /detokenize\n  method: post\n  operationId: detokenize_detokenize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: show_available_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/systemone\n  method: post\n  operationId: create_structured_decision_v1_systemone_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping\n  method: get\n  operationId:\
  \ ping_ping_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping\n  method: post\n  operationId: ping_ping_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invocations\n  method: post\n  operationId: decorated_func_invocations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: create_chat_completion_v1_chat_completions_post\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions/batch\n  method: post\n  operationId: create_batch_chat_completion_v1_chat_completions_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: create_responses_v1_responses_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/responses/{response_id}\n  method: get\n  operationId: retrieve_responses_v1_responses__response_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/responses/{response_id}/cancel\n  method: post\n  operationId: cancel_responses_v1_responses__response_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/completions\n  method: post\n  operationId: create_completion_v1_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: create_messages_v1_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/count_tokens\n  method: post\n  operationId: count_tokens_v1_messages_count_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generative_scoring\n  method: post\n  operationId: create_generative_scoring_generative_scoring_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scale_elastic_ep\n  method: post\n  operationId: scale_elastic_ep_scale_elastic_ep_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /is_scaling_elastic_ep\n  method: post\n  operationId: is_scaling_elastic_ep_is_scaling_elastic_ep_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/compoid-com/agentic-access/compoid-com-agentic-access.yml
summary_line: 23 operations · 15 acting
tags:
- Company
- AI Agents
- MCP
- Digital Repository
- Research Data
- Datasets
- Knowledge Management
- Agent Memory
---
