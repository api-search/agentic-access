---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 9
api_specs:
- filename: argil-assets-api-openapi.yml
  format: yaml
  label: Argil Assets API
  slug: argil-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-assets-api-openapi.yml
- filename: argil-avatars-api-openapi.yml
  format: yaml
  label: Argil Avatars API
  slug: argil-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-avatars-api-openapi.yml
- filename: argil-videos-api-openapi.yml
  format: yaml
  label: Argil Videos API
  slug: argil-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-videos-api-openapi.yml
- filename: argil-voices-api-openapi.yml
  format: yaml
  label: Argil Voices API
  slug: argil-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-voices-api-openapi.yml
- filename: argil-webhooks-api-openapi.yml
  format: yaml
  label: Argil Webhooks API
  slug: argil-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhooks-api-openapi.yml
- filename: argil-account-api-openapi.yml
  format: yaml
  label: Argil Account API
  slug: argil-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-account-api-openapi.yml
- filename: argil-apps-api-openapi.yml
  format: yaml
  label: Argil Apps API
  slug: argil-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-apps-api-openapi.yml
- filename: argil-conversations-api-openapi.yml
  format: yaml
  label: Argil Conversations API
  slug: argil-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-conversations-api-openapi.yml
- filename: argil-elements-api-openapi.yml
  format: yaml
  label: Argil Elements API
  slug: argil-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-elements-api-openapi.yml
- filename: argil-generations-api-openapi.yml
  format: yaml
  label: Argil Generations API
  slug: argil-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-generations-api-openapi.yml
- filename: argil-models-api-openapi.yml
  format: yaml
  label: Argil Models API
  slug: argil-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-models-api-openapi.yml
- filename: argil-responses-api-openapi.yml
  format: yaml
  label: Argil Responses API
  slug: argil-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-responses-api-openapi.yml
- filename: argil-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Argil Webhook endpoints API
  slug: argil-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhook-endpoints-api-openapi.yml
- filename: argil-webhook-events-api-openapi.yml
  format: yaml
  label: Argil Webhook events API
  slug: argil-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhook-events-api-openapi.yml
consequence_counts:
  read: 9
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Argil Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Argil exposes 20 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Argil
provider_slug: argil
slug: argil-agentic-access
source_filename: argil-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/argil-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 11\n    connected: 9\n  by_consequence:\n    write: 11\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos\n  method: get\n  operationId: listVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}\n  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}\n  method: delete\n  operationId: deleteVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}/render\n  method: post\n  operationId: renderVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avatars\n  method:\
  \ post\n  operationId: createAvatar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avatars\n  method: get\n  operationId: listAvatars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /avatars/{id}\n  method: get\n  operationId: getAvatar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voices\n  method: post\n  operationId: createVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voices/{id}\n  method: get\n  operationId: getVoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voices/sync\n  method: post\n  operationId: syncVoices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets\n  method: post\n  operationId: uploadAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{id}\n  method: get\n  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{id}\n  method: delete\n  operationId: deleteAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/argil/agentic-access/argil-agentic-access.yml
summary_line: 20 operations · 11 acting
tags:
- Artificial Intelligence
- Video Generation
- Avatars
- Voice Cloning
- Content Automation
---
