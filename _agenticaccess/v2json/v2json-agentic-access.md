---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: v2json-catalog-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Catalog API
  slug: v2json-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-catalog-api-openapi.yml
- filename: v2json-decode-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Decode API
  slug: v2json-decode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-decode-api-openapi.yml
- filename: v2json-encode-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Encode API
  slug: v2json-encode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-encode-api-openapi.yml
- filename: v2json-operations-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Operations API
  slug: v2json-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-operations-api-openapi.yml
- filename: v2json-verify-api-openapi.yml
  format: yaml
  label: V2JSON (SkyV2X) Verify API
  slug: v2json-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v2json/openapi/v2json-verify-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: V2JSON (SkyV2X) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'V2JSON (SkyV2X) exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: V2JSON (SkyV2X)
provider_slug: v2json
slug: v2json-agentic-access
source_filename: v2json-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-11'\nmethod: generated\nsource: openapi/v2json-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    write: 3\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/decode\n  method: post\n  operationId: decode_api_v1_decode_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/encode\n  method: post\n  operationId: encode_api_v1_encode_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify\n  method: post\n  operationId: verify_api_v1_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/types\n  method: get\n  operationId: types_api_v1_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/samples/{type_id}\n  method: get\n  operationId: sample_api_v1_samples__type_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/v2json/agentic-access/v2json-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- V2X
- C-ITS
- ETSI
- Codec
- Free
- Decoder
- Encoder
- REST API
---
