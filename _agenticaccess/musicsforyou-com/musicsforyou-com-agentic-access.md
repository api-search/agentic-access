---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 10
api_specs:
- filename: musicsforyou-com-account-api-openapi.yml
  format: yaml
  label: 桃源 Account API
  slug: musicsforyou-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-account-api-openapi.yml
- filename: musicsforyou-com-billing-api-openapi.yml
  format: yaml
  label: 桃源 Billing API
  slug: musicsforyou-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-billing-api-openapi.yml
- filename: musicsforyou-com-catalog-api-openapi.yml
  format: yaml
  label: 桃源 Catalog API
  slug: musicsforyou-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-catalog-api-openapi.yml
- filename: musicsforyou-com-compose-api-openapi.yml
  format: yaml
  label: 桃源 Compose API
  slug: musicsforyou-com-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-compose-api-openapi.yml
- filename: musicsforyou-com-edit-api-openapi.yml
  format: yaml
  label: 桃源 Edit API
  slug: musicsforyou-com-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-edit-api-openapi.yml
- filename: musicsforyou-com-generate-api-openapi.yml
  format: yaml
  label: 桃源 Generate API
  slug: musicsforyou-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-generate-api-openapi.yml
- filename: musicsforyou-com-keys-api-openapi.yml
  format: yaml
  label: 桃源 Keys API
  slug: musicsforyou-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-keys-api-openapi.yml
- filename: musicsforyou-com-library-api-openapi.yml
  format: yaml
  label: 桃源 Library API
  slug: musicsforyou-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-library-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 1
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: 桃源 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/api-pack/checkout
operation_count: 20
overview: '桃源 exposes 20 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 8 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 桃源
provider_slug: musicsforyou-com
slug: musicsforyou-com-agentic-access
source_filename: musicsforyou-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/musicsforyou-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 10\n    connected: 10\n  by_consequence:\n    write: 8\n    read: 10\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/prompts/compile\n  method: post\n  operationId: compile_music_prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prompts/revise\n  method:\
  \ post\n  operationId: revise_generation_prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prompts/lint\n  method: post\n  operationId: lint_generation_spec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - music\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/presets\n  method: get\n  operationId: list_presets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - music\n- path: /v1/capabilities\n  method: get\n  operationId: get_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - music\n- path: /v1/songs\n  method: post\n  operationId: create_song\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations\n  method: post\n  operationId: generate_music\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations/{id}\n  method: get\n  operationId: get_generation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - music\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{id}/events\n  method: get\n  operationId: stream_generation_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - music\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{id}/replace-section\n  method: post\n  operationId: replace_section\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tracks/{id}/stems\n  method: post\n  operationId: separate_stems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tracks/{id}/stems\n  method: get\n  operationId: get_stems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - music\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tracks\n  method: get\n  operationId: list_tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - music\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/credits\n  method: get\n  operationId: get_credit_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - music\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - music\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: get\n  operationId: list_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - music\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: create_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{id}\n  method: delete\n  operationId: revoke_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/billing/api-pack/checkout\n  method: post\n  operationId: get_purchase_link\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{id}/webhook\n  method: put\n  operationId: set_api_key_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - music\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/musicsforyou-com/agentic-access/musicsforyou-com-agentic-access.yml
summary_line: 20 operations · 10 acting · 1 human-in-the-loop
tags:
- Company
---
