---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 19
api_specs:
- filename: aiveed-io-auth-api-openapi.yml
  format: yaml
  label: AIVeed Auth API
  slug: aiveed-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-auth-api-openapi.yml
- filename: aiveed-io-batch-api-openapi.yml
  format: yaml
  label: AIVeed Batch API
  slug: aiveed-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-batch-api-openapi.yml
- filename: aiveed-io-credits-api-openapi.yml
  format: yaml
  label: AIVeed Credits API
  slug: aiveed-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-credits-api-openapi.yml
- filename: aiveed-io-discovery-api-openapi.yml
  format: yaml
  label: AIVeed Discovery API
  slug: aiveed-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-discovery-api-openapi.yml
- filename: aiveed-io-docs-api-openapi.yml
  format: yaml
  label: AIVeed Docs API
  slug: aiveed-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-docs-api-openapi.yml
- filename: aiveed-io-generation-api-openapi.yml
  format: yaml
  label: AIVeed Generation API
  slug: aiveed-io-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-generation-api-openapi.yml
- filename: aiveed-io-jobs-api-openapi.yml
  format: yaml
  label: AIVeed Jobs API
  slug: aiveed-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-jobs-api-openapi.yml
- filename: aiveed-io-library-api-openapi.yml
  format: yaml
  label: AIVeed Library API
  slug: aiveed-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-library-api-openapi.yml
- filename: aiveed-io-system-api-openapi.yml
  format: yaml
  label: AIVeed System API
  slug: aiveed-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-system-api-openapi.yml
- filename: aiveed-io-uploads-api-openapi.yml
  format: yaml
  label: AIVeed Uploads API
  slug: aiveed-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-uploads-api-openapi.yml
- filename: aiveed-io-usage-api-openapi.yml
  format: yaml
  label: AIVeed Usage API
  slug: aiveed-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-usage-api-openapi.yml
- filename: aiveed-io-webhooks-api-openapi.yml
  format: yaml
  label: AIVeed Webhooks API
  slug: aiveed-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-webhooks-api-openapi.yml
- filename: aiveed-io-realtime-api-openapi.yml
  format: yaml
  label: AIVeed Realtime API
  slug: aiveed-io-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-realtime-api-openapi.yml
consequence_counts:
  read: 19
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AIVeed Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /auth/keys/{keyId}
operation_count: 32
overview: 'AIVeed exposes 32 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 12 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AIVeed
provider_slug: aiveed-io
slug: aiveed-io-agentic-access
source_filename: aiveed-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/aiveed-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 19\n    acting: 13\n  by_consequence:\n    read: 19\n    write: 12\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/keys\n  method: post\n\
  \  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/keys/{keyId}/rotate\n  method: post\n  operationId: rotateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/keys/{keyId}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate/video\n  method: post\n  operationId: generateVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/image\n  method: post\n  operationId: generateImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/audio\n  method: post\n  operationId: generateAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extend/video\n  method: post\n  operationId: extendVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch\n  method: post\n  operationId: submitBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: delete\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos\n  method: get\n  operationId: listVideos\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}/original\n  method: get\n  operationId: getVideoOriginal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/{id}/original\n  method: get\n  operationId: getImageOriginal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images\n  method: get\n  operationId: listImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n\
  \  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/summary\n  method: get\n  operationId: getUsageSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/limits\n  method: get\n  operationId: getUsageLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sse/tickets\n  method: post\n  operationId: createSseTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sse/jobs/{id}\n  method: get\n  operationId: streamJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs\n  method: get\n  operationId: getDocsUi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aiveed-io/agentic-access/aiveed-io-agentic-access.yml
summary_line: 32 operations · 13 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Audio Generation
- Generative AI
- Media
- MCP
- Webhook
---
