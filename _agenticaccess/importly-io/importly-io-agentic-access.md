---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 12
api_specs:
- filename: importly-io-account-api-openapi.yml
  format: yaml
  label: Importly Account API
  slug: importly-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-account-api-openapi.yml
- filename: importly-io-account-settings-api-openapi.yml
  format: yaml
  label: Importly Account settings API
  slug: importly-io-account-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-account-settings-api-openapi.yml
- filename: importly-io-media-api-openapi.yml
  format: yaml
  label: Importly Media API
  slug: importly-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-media-api-openapi.yml
- filename: importly-io-metadata-api-openapi.yml
  format: yaml
  label: Importly Metadata API
  slug: importly-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-metadata-api-openapi.yml
- filename: importly-io-transcripts-api-openapi.yml
  format: yaml
  label: Importly Transcripts API
  slug: importly-io-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-transcripts-api-openapi.yml
- filename: importly-io-webhooks-api-openapi.yml
  format: yaml
  label: Importly Webhooks API
  slug: importly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-webhooks-api-openapi.yml
consequence_counts:
  read: 12
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Importly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Importly exposes 17 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Importly
provider_slug: importly-io
slug: importly-io-agentic-access
source_filename: importly-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/importly-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 5\n    connected: 12\n  by_consequence:\n    write: 5\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /import\n  method: post\n  operationId: importMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import/status\n  method: get\n  operationId: getImportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcribe\n  method: post\n  operationId: transcribeMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transcribe/status\n  method: get\n  operationId: getTranscriptionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata\n  method: post\n  operationId: getMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata\n  method: get\n  operationId: getMetadataByQuery\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/status\n  method: get\n  operationId: getMetadataStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/basic\n  method: post\n  operationId: getBasicMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/basic\n  method: get\n  operationId: getBasicMetadataByQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata/basic/status\n  method: get\n  operationId: getBasicMetadataStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collection\n\
  \  method: post\n  operationId: listCollectionItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collection/status\n  method: get\n  operationId: getCollectionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /s3-storage\n  method: get\n  operationId: getS3Storage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /s3-storage\n  method: post\n  operationId: saveS3Storage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /s3-storage\n  method: delete\n  operationId: deleteS3Storage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /s3-storage/test\n  method: post\n  operationId: testS3Storage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/importly-io/agentic-access/importly-io-agentic-access.yml
summary_line: 17 operations · 5 acting
tags:
- Company
- Video
- Audio
- Transcription
- Media
- Metadata
- MCP
- Webhook
---
