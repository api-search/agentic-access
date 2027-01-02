---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: openqr-io-files-api-openapi.yml
  format: yaml
  label: OpenQR.io Files API
  slug: openqr-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-files-api-openapi.yml
- filename: openqr-io-folders-api-openapi.yml
  format: yaml
  label: OpenQR.io Folders API
  slug: openqr-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-folders-api-openapi.yml
- filename: openqr-io-qr-codes-api-openapi.yml
  format: yaml
  label: OpenQR.io QR Codes API
  slug: openqr-io-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-qr-codes-api-openapi.yml
- filename: openqr-io-users-api-openapi.yml
  format: yaml
  label: OpenQR.io Users API
  slug: openqr-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-users-api-openapi.yml
consequence_counts:
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenQR.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'OpenQR.io exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenQR.io
provider_slug: openqr-io
slug: openqr-io-agentic-access
source_filename: openqr-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/openqr-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 8\n    connected: 6\n  by_consequence:\n    write: 8\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /folders\n  method: post\n  operationId: CreateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders\n  method: get\n  operationId: GetFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders/{folder_id}\n  method: post\n  operationId: UpdateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{folder_id}/delete\n  method: post\n  operationId: DeleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qr-codes\n  method: post\n  operationId: CreateQRCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qr-codes\n  method: get\n  operationId: GetQRCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qr-codes/preview\n  method: post\n  operationId: PreviewQRCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qr-codes/preview/save\n  method: post\n  operationId: SavePreviewedQRCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qr-codes/{qr_code_id}\n  method: post\n  operationId: UpdateQRCode\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qr-codes/{qr_code_id}\n  method: get\n  operationId: ViewQRCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qr-codes/{qr_code_id}/archive\n  method: post\n  operationId: ArchiveQRCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/qr-logos\n  method: post\n  operationId: UploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/qr-logos\n  method: get\n  operationId: GetFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: GetUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openqr-io/agentic-access/openqr-io-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Company
- QR Codes
- Dynamic QR Codes
- Marketing
- Analytics
- MCP
- Link Management
---
