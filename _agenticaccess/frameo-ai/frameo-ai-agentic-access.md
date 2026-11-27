---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 12
api_specs:
- filename: frameo-ai-account-api-openapi.yml
  format: yaml
  label: Frameo Account API
  slug: frameo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameo-ai/openapi/frameo-ai-account-api-openapi.yml
- filename: frameo-ai-events-api-openapi.yml
  format: yaml
  label: Frameo Events API
  slug: frameo-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameo-ai/openapi/frameo-ai-events-api-openapi.yml
- filename: frameo-ai-generations-api-openapi.yml
  format: yaml
  label: Frameo Generations API
  slug: frameo-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameo-ai/openapi/frameo-ai-generations-api-openapi.yml
- filename: frameo-ai-models-api-openapi.yml
  format: yaml
  label: Frameo Models API
  slug: frameo-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameo-ai/openapi/frameo-ai-models-api-openapi.yml
- filename: frameo-ai-uploads-api-openapi.yml
  format: yaml
  label: Frameo Uploads API
  slug: frameo-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameo-ai/openapi/frameo-ai-uploads-api-openapi.yml
- filename: frameo-ai-webhooks-api-openapi.yml
  format: yaml
  label: Frameo Webhooks API
  slug: frameo-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameo-ai/openapi/frameo-ai-webhooks-api-openapi.yml
consequence_counts:
  read: 12
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Frameo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Frameo exposes 18 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Frameo
provider_slug: frameo-ai
slug: frameo-ai-agentic-access
source_filename: frameo-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/frameo-ai-account-api-openapi.yml, openapi/frameo-ai-events-api-openapi.yml,\n  openapi/frameo-ai-generations-api-openapi.yml, openapi/frameo-ai-models-api-openapi.yml, openapi/frameo-ai-uploads-api-openapi.yml,\n  openapi/frameo-ai-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 12\n    acting: 6\n  by_consequence:\n    read: 12\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: whoami_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balance\n  method:\
  \ get\n  operationId: balance_v1_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: list_events_v1_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}\n  method: get\n  operationId: get_event_v1_events__event_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/estimates\n  method: post\n  operationId: estimate_v1_estimates_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations\n  method: post\n  operationId: create_generation_v1_generations_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations\n  method: get\n  operationId: list_generations_v1_generations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{generation_id}\n  method: get\n  operationId: get_generation_v1_generations__generation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  operationId: catalog_models_v1_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n\
  \  method: get\n  operationId: models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: create_upload_v1_uploads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints\n  method: get\n  operationId: list_endpoints_v1_webhook_endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_endpoints\n  method: post\n  operationId: create_endpoint_v1_webhook_endpoints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints/{endpoint_id}\n  method: get\n  operationId: get_endpoint_v1_webhook_endpoints__endpoint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_endpoints/{endpoint_id}\n  method: patch\n  operationId: update_endpoint_v1_webhook_endpoints__endpoint_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints/{endpoint_id}\n  method: delete\n  operationId: delete_endpoint_v1_webhook_endpoints__endpoint_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints/{endpoint_id}/rotate_secret\n  method: post\n  operationId: rotate_secret_v1_webhook_endpoints__endpoint_id__rotate_secret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints/{endpoint_id}/deliveries\n  method: get\n  operationId: list_deliveries_v1_webhook_endpoints__endpoint_id__deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n"
source_yaml_url: https://artifacts.apis.io/frameo-ai/agentic-access/frameo-ai-agentic-access.yml
summary_line: 18 operations · 6 acting
tags:
- Artificial Intelligence
- Video
- Production
- Platform
- Creative
---
