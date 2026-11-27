---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: kbeautyverified-com-ask-api-openapi.yml
  format: yaml
  label: KBeauty Verified Ask API
  slug: kbeautyverified-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-ask-api-openapi.yml
- filename: kbeautyverified-com-check-api-openapi.yml
  format: yaml
  label: KBeauty Verified Check API
  slug: kbeautyverified-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-check-api-openapi.yml
- filename: kbeautyverified-com-ingredients-api-openapi.yml
  format: yaml
  label: KBeauty Verified Ingredients API
  slug: kbeautyverified-com-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-ingredients-api-openapi.yml
- filename: kbeautyverified-com-products-api-openapi.yml
  format: yaml
  label: KBeauty Verified Products API
  slug: kbeautyverified-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-products-api-openapi.yml
- filename: kbeautyverified-com-recalls-api-openapi.yml
  format: yaml
  label: KBeauty Verified Recalls API
  slug: kbeautyverified-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-recalls-api-openapi.yml
- filename: kbeautyverified-com-sources-api-openapi.yml
  format: yaml
  label: KBeauty Verified Sources API
  slug: kbeautyverified-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-sources-api-openapi.yml
- filename: kbeautyverified-com-updates-api-openapi.yml
  format: yaml
  label: KBeauty Verified Updates API
  slug: kbeautyverified-com-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kbeautyverified-com/openapi/kbeautyverified-com-updates-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KBeauty Verified Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'KBeauty Verified exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KBeauty Verified
provider_slug: kbeautyverified-com
slug: kbeautyverified-com-agentic-access
source_filename: kbeautyverified-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kbeautyverified-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ask\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /ingredients\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recalls\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /updates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kbeautyverified-com/agentic-access/kbeautyverified-com-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Cosmetics
- Regulatory Compliance
- Ingredient checker
- K-Beauty
- Export compliance
- Recalls
---
