---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: putput-io-auth-api-openapi.yml
  format: yaml
  label: PutPut Auth API
  slug: putput-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-auth-api-openapi.yml
- filename: putput-io-files-api-openapi.yml
  format: yaml
  label: PutPut Files API
  slug: putput-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-files-api-openapi.yml
- filename: putput-io-upload-api-openapi.yml
  format: yaml
  label: PutPut Upload API
  slug: putput-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/putput-io/openapi/putput-io-upload-api-openapi.yml
consequence_counts:
  read: 3
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PutPut Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'PutPut exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PutPut
provider_slug: putput-io
slug: putput-io-agentic-access
source_filename: putput-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/putput-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 5\n    connected: 3\n  by_consequence:\n    write: 5\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/guest\n  method: post\n  operationId: createGuestToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/upload/presign\n  method: post\n  operationId: presignUpload\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/upload/confirm\n  method: post\n  operationId: confirmUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/upload/url\n  method: post\n  operationId: uploadFromUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/files\n  method: get\n  operationId: listFiles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/files/{id}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/files/{id}/download\n  method: get\n  operationId: downloadFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/files/{id}/stats\n  method: get\n  operationId: getFileStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/putput-io/agentic-access/putput-io-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- File Upload
- API Service
- Cloud Storage
- Software-as-a-Service
- Shutdown
---
