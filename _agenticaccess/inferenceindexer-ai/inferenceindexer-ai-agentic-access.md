---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 19
api_specs:
- filename: inferenceindexer-ai-auth-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Auth API
  slug: inferenceindexer-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-auth-api-openapi.yml
- filename: inferenceindexer-ai-embeddings-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Embeddings API
  slug: inferenceindexer-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-embeddings-api-openapi.yml
- filename: inferenceindexer-ai-explain-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Explain API
  slug: inferenceindexer-ai-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-explain-api-openapi.yml
- filename: inferenceindexer-ai-export-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Export API
  slug: inferenceindexer-ai-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-export-api-openapi.yml
- filename: inferenceindexer-ai-health-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Health API
  slug: inferenceindexer-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-health-api-openapi.yml
- filename: inferenceindexer-ai-inferenceindexer-api-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai InferenceIndexer API
  slug: inferenceindexer-ai-inferenceindexer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-inferenceindexer-api-api-openapi.yml
- filename: inferenceindexer-ai-models-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Models API
  slug: inferenceindexer-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-models-api-openapi.yml
- filename: inferenceindexer-ai-providers-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Providers API
  slug: inferenceindexer-ai-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-providers-api-openapi.yml
- filename: inferenceindexer-ai-recommend-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Recommend API
  slug: inferenceindexer-ai-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-recommend-api-openapi.yml
- filename: inferenceindexer-ai-sit-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Sit API
  slug: inferenceindexer-ai-sit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-sit-api-openapi.yml
- filename: inferenceindexer-ai-tpi-api-openapi.yml
  format: yaml
  label: InferenceIndexer.ai Tpi API
  slug: inferenceindexer-ai-tpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferenceindexer-ai/openapi/inferenceindexer-ai-tpi-api-openapi.yml
consequence_counts:
  read: 19
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: InferenceIndexer.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'InferenceIndexer.ai exposes 24 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InferenceIndexer.ai
provider_slug: inferenceindexer-ai
slug: inferenceindexer-ai-agentic-access
source_filename: inferenceindexer-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/inferenceindexer-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 19\n    acting: 5\n  by_consequence:\n    read: 19\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tpi/latest\n  method: get\n  operationId: get_sit_latest_v1_tpi_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sit/composite/latest\n\
  \  method: get\n  operationId: get_sit_latest_v1_sit_composite_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tpi/history\n  method: get\n  operationId: get_sit_history_v1_tpi_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sit/composite/history\n  method: get\n  operationId: get_sit_history_v1_sit_composite_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: get\n  operationId: get_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/embeddings\n  method: get\n  operationId: get_embeddings_v1_embeddings_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recommend\n  method: get\n  operationId: recommend_get_alias_v1_recommend_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recommend\n  method: post\n  operationId: recommend_v1_recommend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recommend/stats\n  method: get\n  operationId: recommend_stats_v1_recommend_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/explain\n\
  \  method: get\n  operationId: explain_v1_explain_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/submit\n  method: post\n  operationId: submit_provider_v1_providers_submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/providers\n  method: get\n  operationId: get_providers_v1_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{provider_name}\n  method: get\n  operationId: get_provider_detail_v1_providers__provider_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}/endpoints\n  method: get\n  operationId: get_model_endpoints_v1_models__model_id__endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}/history\n  method: get\n  operationId: get_model_history_v1_models__model_id__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}\n  method: get\n  operationId: get_model_v1_models__model_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export/snapshots\n  method: get\n  operationId: export_snapshots_v1_export_snapshots_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/signup\n  method: post\n  operationId: signup_v1_auth_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/anonymous\n  method: post\n  operationId: anonymous_signup_v1_auth_anonymous_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/me\n  method: get\n  operationId: get_me_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/regenerate-key\n  method: post\n  operationId: regenerate_key_v1_auth_regenerate_key_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/sources\n  method: get\n  operationId: public_health_sources_v1_health_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/inferenceindexer-ai/agentic-access/inferenceindexer-ai-agentic-access.yml
summary_line: 24 operations · 5 acting
tags:
- Artificial Intelligence
- Inference
- Pricing
- Data
- Platform
- Company
---
