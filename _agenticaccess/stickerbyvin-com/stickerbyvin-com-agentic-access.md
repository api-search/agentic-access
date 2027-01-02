---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: stickerbyvin-com-bulk-api-openapi.yml
  format: yaml
  label: StickerByVIN Bulk API
  slug: stickerbyvin-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-bulk-api-openapi.yml
- filename: stickerbyvin-com-vin-decode-api-openapi.yml
  format: yaml
  label: StickerByVIN VIN decode API
  slug: stickerbyvin-com-vin-decode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-vin-decode-api-openapi.yml
- filename: stickerbyvin-com-window-sticker-api-openapi.yml
  format: yaml
  label: StickerByVIN Window sticker API
  slug: stickerbyvin-com-window-sticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-window-sticker-api-openapi.yml
- filename: stickerbyvin-com-account-api-openapi.yml
  format: yaml
  label: StickerByVIN Account API
  slug: stickerbyvin-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-account-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StickerByVIN Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'StickerByVIN exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StickerByVIN
provider_slug: stickerbyvin-com
slug: stickerbyvin-com-agentic-access
source_filename: stickerbyvin-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/stickerbyvin-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /availability\n  method: get\n  operationId: getAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decode\n  method: get\n  operationId: decodeVin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sticker\n  method: get\n  operationId:\
  \ getSticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk\n  method: post\n  operationId: createBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/{id}\n  method: get\n  operationId: getBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /demo/decode\n  method: get\n  operationId: demoDecodeVin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stickerbyvin-com/agentic-access/stickerbyvin-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Company
- VIN
- Automotive
- Data API
- Window sticker
---
