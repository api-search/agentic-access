---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 11
api_specs:
- filename: songbrain-ai-about-api-openapi.yml
  format: yaml
  label: songbrain-ai About API
  slug: songbrain-ai-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-about-api-openapi.yml
- filename: songbrain-ai-account-api-openapi.yml
  format: yaml
  label: songbrain-ai Account API
  slug: songbrain-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-account-api-openapi.yml
- filename: songbrain-ai-examples-no-key-api-openapi.yml
  format: yaml
  label: songbrain-ai Examples (no key) API
  slug: songbrain-ai-examples-no-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-examples-no-key-api-openapi.yml
- filename: songbrain-ai-songs-api-openapi.yml
  format: yaml
  label: songbrain-ai Songs API
  slug: songbrain-ai-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-songs-api-openapi.yml
- filename: songbrain-ai-webhooks-api-openapi.yml
  format: yaml
  label: songbrain-ai Webhooks API
  slug: songbrain-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: songbrain-ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/test
operation_count: 15
overview: 'songbrain-ai exposes 15 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: songbrain-ai
provider_slug: songbrain-ai
slug: songbrain-ai-agentic-access
source_filename: songbrain-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-30'\nmethod: generated\nsource: openapi/songbrain-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 11\n    acting: 4\n  by_consequence:\n    read: 11\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: pricing_pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /examples\n  method: get\n\
  \  operationId: list_examples_examples_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /examples/{example_id}\n  method: get\n  operationId: get_example_examples__example_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /examples/{example_id}/shot-plan\n  method: get\n  operationId: get_example_shot_plan_examples__example_id__shot_plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /songs\n  method: post\n  operationId: create_song_songs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /songs\n  method: get\n  operationId: list_songs_songs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /songs/{song_id}\n  method: get\n  operationId: get_song_songs__song_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /songs/{song_id}\n  method: delete\n  operationId: delete_song_songs__song_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /songs/{song_id}/shot-plan\n  method: get\n  operationId: get_song_shot_plan_songs__song_id__shot_plan_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /songs/{song_id}/direction\n  method: post\n  operationId: add_direction_songs__song_id__direction_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account\n  method: get\n  operationId: account_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/test\n  method: post\n  operationId: webhook_test_webhooks_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/deliveries\n  method: get\n  operationId: webhook_deliveries_webhooks_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/songbrain-ai/agentic-access/songbrain-ai-agentic-access.yml
summary_line: 15 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Music
- Video
---
