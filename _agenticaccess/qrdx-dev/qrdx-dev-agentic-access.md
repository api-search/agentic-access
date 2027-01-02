---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 19
api_specs:
- filename: qrdx-dev-ai-art-api-openapi.yml
  format: yaml
  label: QRdx AI art API
  slug: qrdx-dev-ai-art-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-ai-art-api-openapi.yml
- filename: qrdx-dev-barcodes-api-openapi.yml
  format: yaml
  label: QRdx Barcodes API
  slug: qrdx-dev-barcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-barcodes-api-openapi.yml
- filename: qrdx-dev-codes-api-openapi.yml
  format: yaml
  label: QRdx Codes API
  slug: qrdx-dev-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-codes-api-openapi.yml
- filename: qrdx-dev-community-api-openapi.yml
  format: yaml
  label: QRdx Community API
  slug: qrdx-dev-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-community-api-openapi.yml
- filename: qrdx-dev-conversions-api-openapi.yml
  format: yaml
  label: QRdx Conversions API
  slug: qrdx-dev-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-conversions-api-openapi.yml
- filename: qrdx-dev-hooks-api-openapi.yml
  format: yaml
  label: QRdx Hooks API
  slug: qrdx-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-hooks-api-openapi.yml
- filename: qrdx-dev-path-aliases-api-openapi.yml
  format: yaml
  label: QRdx Path aliases API
  slug: qrdx-dev-path-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-path-aliases-api-openapi.yml
- filename: qrdx-dev-profile-api-openapi.yml
  format: yaml
  label: QRdx Profile API
  slug: qrdx-dev-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-profile-api-openapi.yml
- filename: qrdx-dev-qr-images-api-openapi.yml
  format: yaml
  label: QRdx QR images API
  slug: qrdx-dev-qr-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-qr-images-api-openapi.yml
- filename: qrdx-dev-scans-api-openapi.yml
  format: yaml
  label: QRdx Scans API
  slug: qrdx-dev-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-scans-api-openapi.yml
- filename: qrdx-dev-themes-api-openapi.yml
  format: yaml
  label: QRdx Themes API
  slug: qrdx-dev-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-themes-api-openapi.yml
consequence_counts:
  read: 19
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QRdx Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'QRdx exposes 32 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QRdx
provider_slug: qrdx-dev
slug: qrdx-dev-agentic-access
source_filename: qrdx-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/qrdx-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 19\n    acting: 13\n  by_consequence:\n    read: 19\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /qr\n  method: get\n  operationId: getQrImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /community/items\n  method: get\n  operationId: listCommunityItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /community/items/{id}\n  method: get\n\
  \  operationId: getCommunityItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes\n  method: get\n  operationId: listCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes\n  method: post\n  operationId: createCodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /codes/{id}\n  method: get\n  operationId: getCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /codes/{id}\n  method: patch\n  operationId: updateCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /codes/{id}\n  method: delete\n  operationId: deleteCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /codes/{id}/scans\n  method: get\n  operationId: getCodeScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /health\n  method: get\n  operationId: getCodeHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes/{id}/aliases\n  method: get\n  operationId: listCodeAliases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes/{id}/aliases\n  method: post\n  operationId: addCodeAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /codes/{id}/aliases/{aliasId}\n  method: delete\n  operationId: deleteCodeAlias\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions\n  method: post\n  operationId: createConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks\n  method: get\n  operationId: listHooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hooks\n  method: post\n  operationId: createHook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks/{id}\n  method: get\n  operationId: getHook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hooks/{id}\n  method: delete\n  operationId: deleteHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks/sample\n  method: get\n  operationId: getHookSamples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand-kit\n  method: get\n  operationId: getBrandKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - themes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /themes\n  method: get\n  operationId: listThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - themes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /themes/{themeId}\n  method: get\n  operationId: getTheme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - themes:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /barcode\n  method: get\n  operationId: getBarcodeImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /barcode\n  method: post\n  operationId: createBarcodeImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /barcodes\n  method: get\n  operationId: listBarcodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /barcodes\n  method: post\n  operationId: createBarcode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /barcodes/{id}\n  method: get\n  operationId: getBarcode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /barcodes/{id}\n  method: patch\n  operationId: updateBarcode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /barcodes/{id}\n  method: delete\n  operationId: deleteBarcode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /barcodes/{id}/image\n  method: get\n  operationId: getSavedBarcodeImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - codes:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /art\n  method: post\n  operationId: createArt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - codes:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/qrdx-dev/agentic-access/qrdx-dev-agentic-access.yml
summary_line: 32 operations · 13 acting
tags:
- Company
- QR Codes
- Dynamic QR Codes
- Barcodes
- Analytics
- Open Source
- MCP
- REST API
---
