---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 4
api_specs:
- filename: treblo-credits-api-openapi.yml
  format: yaml
  label: Treblo Credits API
  slug: treblo-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblo/openapi/treblo-credits-api-openapi.yml
- filename: treblo-generations-api-openapi.yml
  format: yaml
  label: Treblo Generations API
  slug: treblo-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblo/openapi/treblo-generations-api-openapi.yml
- filename: treblo-health-qgalhsxmqd-api-openapi.yml
  format: yaml
  label: Treblo Health QGALHsXMqd API
  slug: treblo-health-qgalhsxmqd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblo/openapi/treblo-health-qgalhsxmqd-api-openapi.yml
- filename: treblo-uploads-api-openapi.yml
  format: yaml
  label: Treblo Uploads API
  slug: treblo-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblo/openapi/treblo-uploads-api-openapi.yml
consequence_counts:
  read: 4
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Treblo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Treblo exposes 17 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Treblo
provider_slug: treblo
slug: treblo-agentic-access
source_filename: treblo-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/treblo-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 13\n    connected: 4\n  by_consequence:\n    write: 13\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/generations/v2\n  method: post\n  operationId: generate_v1_generations_v2_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations\n  method: post\n  operationId: generate_v1_generations_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/v2/extend\n  method: post\n  operationId: extend_v1_generations_v2_extend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/extend\n  method: post\n  operationId: extend_v1_generations_extend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/generations/v2/inpaint\n  method: post\n  operationId: inpaint_v1_generations_v2_inpaint_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/inpaint\n  method: post\n  operationId: inpaint_v1_generations_inpaint_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/{task_id}\n  method: get\n  operationId: get_task_v1_generations__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/generations/status/{task_id}\n  method: get\n  operationId: get_task_status_v1_generations_status__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/v3\n  method: post\n  operationId: generate_v3_v1_generations_v3_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/v3/lyrics-length\n  method: post\n  operationId: lyrics_length_v3_v1_generations_v3_lyrics_length_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/v3/extend\n  method: post\n  operationId: extend_v3_v1_generations_v3_extend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/v3/reference\n  method: post\n  operationId: reference_v3_v1_generations_v3_reference_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/v3/inpaint\n  method: post\n  operationId: inpaint_v3_v1_generations_v3_inpaint_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/v3/stems\n  method: post\n  operationId: stems_v3_v1_generations_v3_stems_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits/balance\n  method: get\n  operationId: get_balance_v1_credits_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: upload_audio_v1_uploads_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health-qGALHsXMqd\n  method: head\n  operationId: health_health_qGALHsXMqd_head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/treblo/agentic-access/treblo-agentic-access.yml
summary_line: 17 operations · 13 acting
tags:
- Company
- Artificial Intelligence
- Music
- Audio
- Generative AI
- Song Generation
- Webhook
---
