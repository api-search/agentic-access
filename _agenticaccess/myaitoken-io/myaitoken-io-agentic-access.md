---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 14
api_specs:
- filename: myaitoken-io-billing-api-openapi.yml
  format: yaml
  label: MyAi Network Billing API
  slug: myaitoken-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-billing-api-openapi.yml
- filename: myaitoken-io-confirm-api-openapi.yml
  format: yaml
  label: MyAi Network Confirm API
  slug: myaitoken-io-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-confirm-api-openapi.yml
- filename: myaitoken-io-healthz-api-openapi.yml
  format: yaml
  label: MyAi Network Healthz API
  slug: myaitoken-io-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-healthz-api-openapi.yml
- filename: myaitoken-io-incidents-api-openapi.yml
  format: yaml
  label: MyAi Network Incidents API
  slug: myaitoken-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-incidents-api-openapi.yml
- filename: myaitoken-io-incidents-json-api-openapi.yml
  format: yaml
  label: MyAi Network Incidents.json API
  slug: myaitoken-io-incidents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-incidents-json-api-openapi.yml
- filename: myaitoken-io-inference-api-openapi.yml
  format: yaml
  label: MyAi Network Inference API
  slug: myaitoken-io-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-inference-api-openapi.yml
- filename: myaitoken-io-keys-api-openapi.yml
  format: yaml
  label: MyAi Network Keys API
  slug: myaitoken-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-keys-api-openapi.yml
- filename: myaitoken-io-kyt-infinihash-api-openapi.yml
  format: yaml
  label: MyAi Network KYT (Infinihash) API
  slug: myaitoken-io-kyt-infinihash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-kyt-infinihash-api-openapi.yml
- filename: myaitoken-io-status-infinihash-com-api-openapi.yml
  format: yaml
  label: MyAi Network Status.infinihash.com API
  slug: myaitoken-io-status-infinihash-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-status-infinihash-com-api-openapi.yml
- filename: myaitoken-io-status-json-api-openapi.yml
  format: yaml
  label: MyAi Network Status.json API
  slug: myaitoken-io-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-status-json-api-openapi.yml
- filename: myaitoken-io-subscribe-api-openapi.yml
  format: yaml
  label: MyAi Network Subscribe API
  slug: myaitoken-io-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-subscribe-api-openapi.yml
- filename: myaitoken-io-transcription-api-openapi.yml
  format: yaml
  label: MyAi Network Transcription API
  slug: myaitoken-io-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-transcription-api-openapi.yml
- filename: myaitoken-io-unsubscribe-api-openapi.yml
  format: yaml
  label: MyAi Network Unsubscribe API
  slug: myaitoken-io-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-unsubscribe-api-openapi.yml
- filename: myaitoken-io-chat-completions-api-openapi.yml
  format: yaml
  label: MyAi Network Chat Completions API
  slug: myaitoken-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-chat-completions-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: MyAi Network Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /keys/agent/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /credits/checkout
operation_count: 30
overview: 'MyAi Network exposes 30 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 14 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MyAi Network
provider_slug: myaitoken-io
slug: myaitoken-io-agentic-access
source_filename: myaitoken-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/myaitoken-io-openapi.yml, openapi/myaitoken-io-status-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 16\n    connected: 14\n  by_consequence:\n    write: 14\n    read: 14\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screen/public\n \
  \ method: post\n  operationId: publicScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/auto-issue\n  method: post\n  operationId: autoIssueKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote\n  method: post\n  operationId: quoteJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{id}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/{id}/results\n  method: get\n  operationId: getBatchResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /credits/history\n  method: get\n  operationId: getCreditHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/link-email\n  method: post\n  operationId: linkEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embeddings\n  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/speech\n  method: post\n  operationId: createSpeech\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches\n  method: post\n  operationId: createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/agent\n  method: post\n  operationId: createAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/agent\n  method: get\n \
  \ operationId: listAgentKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/agent/{key_id}\n  method: patch\n  operationId: updateAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/agent/{key_id}\n  method: delete\n  operationId: revokeAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status.json\n  method: get\n  operationId: status_json_api_status_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/incidents.json\n  method: get\n  operationId: incidents_json_api_incidents_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/incidents/open\n  method: post\n  operationId: webhook_open_api_incidents_open_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/incidents/close\n  method: post\n  operationId: webhook_close_api_incidents_close_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/subscribe\n  method: post\n  operationId: subscribe_api_subscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/confirm\n  method: get\n  operationId: confirm_api_confirm_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/unsubscribe\n  method: get\n  operationId: unsubscribe_api_unsubscribe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/myaitoken-io/agentic-access/myaitoken-io-agentic-access.yml
summary_line: 30 operations · 16 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Inference
- OpenAI-Compatible
- GPU
- Transcription
- Speech-to-Text
- Decentralized Compute
---
