---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: reworkd-public-api-openapi.yml
  format: yaml
  label: Reworkd Public API
  slug: reworkd-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reworkd/openapi/reworkd-public-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Reworkd Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Reworkd exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Reworkd
provider_slug: reworkd
slug: reworkd-agentic-access
source_filename: reworkd-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/reworkd-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cookies\n  method: get\n  operationId: get_cookies_v1_cookies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cookies\n  method: post\n  operationId: set_cookies_v1_cookies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reviews/{group_id}\n  method: get\n  operationId: get_latest_reviews_v1_reviews__group_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/local-storage\n  method: get\n  operationId: get_local_storage_v1_local_storage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/local-storage\n  method: post\n  operationId: set_local_storage_v1_local_storage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outputs/{group_id}\n\
  \  method: get\n  operationId: get_output_v1_outputs__group_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reworkd/agentic-access/reworkd-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Company
- Web Scraping
- Data Extraction
- Artificial Intelligence
- AI Agents
- Y Combinator
- Defunct
---
