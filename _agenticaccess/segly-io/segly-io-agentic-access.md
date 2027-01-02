---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 10
api_specs:
- filename: segly-io-api-keys-api-openapi.yml
  format: yaml
  label: Segly Api Keys API
  slug: segly-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-api-keys-api-openapi.yml
- filename: segly-io-capabilities-api-openapi.yml
  format: yaml
  label: Segly Capabilities API
  slug: segly-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-capabilities-api-openapi.yml
- filename: segly-io-credit-packs-api-openapi.yml
  format: yaml
  label: Segly Credit Packs API
  slug: segly-io-credit-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-credit-packs-api-openapi.yml
- filename: segly-io-layer-predictions-api-openapi.yml
  format: yaml
  label: Segly Layer Predictions API
  slug: segly-io-layer-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-layer-predictions-api-openapi.yml
- filename: segly-io-openapi-json-api-openapi.yml
  format: yaml
  label: Segly Openapi.json API
  slug: segly-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-openapi-json-api-openapi.yml
- filename: segly-io-payment-capabilities-api-openapi.yml
  format: yaml
  label: Segly Payment Capabilities API
  slug: segly-io-payment-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-payment-capabilities-api-openapi.yml
- filename: segly-io-segmentations-api-openapi.yml
  format: yaml
  label: Segly Segmentations API
  slug: segly-io-segmentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-segmentations-api-openapi.yml
- filename: segly-io-uploads-api-openapi.yml
  format: yaml
  label: Segly Uploads API
  slug: segly-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-uploads-api-openapi.yml
- filename: segly-io-well-known-api-openapi.yml
  format: yaml
  label: Segly .well Known API
  slug: segly-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-well-known-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Segly Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{key_id}
operation_count: 18
overview: 'Segly exposes 18 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Segly
provider_slug: segly-io
slug: segly-io-agentic-access
source_filename: segly-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/segly-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 10\n    acting: 8\n  by_consequence:\n    read: 10\n    write: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment-capabilities\n  method: get\n  operationId: getPaymentCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/credit-packs\n  method: get\n  operationId: listCreditPacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getAgentOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getRootOAuthResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/v1\n  method: get\n  operationId: getV1OAuthResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n\
  \  operationId: getMcpOAuthResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{key_id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n     \
  \ purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}/content\n  method: put\n  operationId: putUploadContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}/complete\n  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}\n  method: delete\n  operationId: deleteUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/layer-predictions\n  method: post\n  operationId: predictLayers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/segmentations\n  method: post\n  operationId: createSegmentation\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/segmentations\n  method: get\n  operationId: listSegmentations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/segmentations/{job_id}\n  method: get\n  operationId: getSegmentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/segly-io/agentic-access/segly-io-agentic-access.yml
summary_line: 18 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
- Animation
- Graphics
- Layer Separation
- Tools
---
