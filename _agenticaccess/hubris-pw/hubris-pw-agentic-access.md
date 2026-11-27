---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 12
api_specs:
- filename: hubris-pw-audio-api-openapi.yml
  format: yaml
  label: Hubris Audio API
  slug: hubris-pw-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-audio-api-openapi.yml
- filename: hubris-pw-decisions-api-openapi.yml
  format: yaml
  label: Hubris Decisions API
  slug: hubris-pw-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-decisions-api-openapi.yml
- filename: hubris-pw-embeddings-api-openapi.yml
  format: yaml
  label: Hubris Embeddings API
  slug: hubris-pw-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-embeddings-api-openapi.yml
- filename: hubris-pw-images-api-openapi.yml
  format: yaml
  label: Hubris Images API
  slug: hubris-pw-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-images-api-openapi.yml
- filename: hubris-pw-integrations-api-openapi.yml
  format: yaml
  label: Hubris Integrations API
  slug: hubris-pw-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-integrations-api-openapi.yml
- filename: hubris-pw-management-api-openapi.yml
  format: yaml
  label: Hubris Management API
  slug: hubris-pw-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-management-api-openapi.yml
- filename: hubris-pw-messages-api-openapi.yml
  format: yaml
  label: Hubris Messages API
  slug: hubris-pw-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-messages-api-openapi.yml
- filename: hubris-pw-metrics-api-openapi.yml
  format: yaml
  label: Hubris Metrics API
  slug: hubris-pw-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-metrics-api-openapi.yml
- filename: hubris-pw-models-api-openapi.yml
  format: yaml
  label: Hubris Models API
  slug: hubris-pw-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-models-api-openapi.yml
- filename: hubris-pw-rerank-api-openapi.yml
  format: yaml
  label: Hubris Rerank API
  slug: hubris-pw-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-rerank-api-openapi.yml
- filename: hubris-pw-responses-api-openapi.yml
  format: yaml
  label: Hubris Responses API
  slug: hubris-pw-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-responses-api-openapi.yml
- filename: hubris-pw-usage-api-openapi.yml
  format: yaml
  label: Hubris Usage API
  slug: hubris-pw-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-usage-api-openapi.yml
- filename: hubris-pw-videos-api-openapi.yml
  format: yaml
  label: Hubris Videos API
  slug: hubris-pw-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-videos-api-openapi.yml
- filename: hubris-pw-chat-completions-api-openapi.yml
  format: yaml
  label: Hubris Chat Completions API
  slug: hubris-pw-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-chat-completions-api-openapi.yml
consequence_counts:
  read: 12
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hubris Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Hubris exposes 28 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hubris
provider_slug: hubris-pw
slug: hubris-pw-agentic-access
source_filename: hubris-pw-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hubris-pw-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 16\n    connected: 12\n  by_consequence:\n    write: 16\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/audio/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/speech\n  method: post\n  operationId: createSpeech\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - videos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/{id}\n  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/{id}/content\n  method: get\n  operationId: getVideoContent\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video/transcriptions\n  method: post\n  operationId: createVideoTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/metrics\n  method: get\n  operationId: getMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/bitrix24/connectors\n  method: post\n  operationId: createBitrix24Connector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/bitrix24/connectors\n  method: get\n  operationId: listBitrix24Connectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/bitrix24/connectors/{id}\n  method: delete\n  operationId: deleteBitrix24Connector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - models:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/videos/models\n  method: get\n  operationId: listVideoModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/generations\n  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embeddings\n  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions\n  method: post\n  operationId: createDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rerank\n  method: post\n  operationId: createRerank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}\n  method: get\n  operationId: getApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/{id}\n  method: patch\n  operationId: updateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}\n  method: delete\n  operationId: deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/key\n  method: get\n  operationId: getCurrentKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions\n  method: get\n  operationId:\
  \ listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hubris-pw/agentic-access/hubris-pw-agentic-access.yml
summary_line: 28 operations · 16 acting
tags:
- Artificial Intelligence
- Gateways
- Models
- OpenAI-Compatible
- Russian
---
