---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: playablegift-com-agent-api-openapi.yml
  format: yaml
  label: Playable Gift Agent API
  slug: playablegift-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-agent-api-openapi.yml
- filename: playablegift-com-make-api-openapi.yml
  format: yaml
  label: Playable Gift Make API
  slug: playablegift-com-make-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-make-api-openapi.yml
- filename: playablegift-com-preview-api-openapi.yml
  format: yaml
  label: Playable Gift Preview API
  slug: playablegift-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-preview-api-openapi.yml
consequence_counts:
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Playable Gift Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Playable Gift exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Playable Gift
provider_slug: playablegift-com
slug: playablegift-com-agentic-access
source_filename: playablegift-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/playablegift-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 3\n    connected: 6\n  by_consequence:\n    write: 3\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/make\n  method: post\n  operationId: make_game\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/make/{idempotencyKey}\n  method: get\n  operationId: get_made_game\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/catalog\n  method: get\n  operationId: get_gift_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/games\n  method: post\n  operationId: create_custom_game\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/gift\n  method: get\n  operationId: get_gift\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/gift/revisions\n  method: get\n  operationId: get_gift_history\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/gift/revisions\n  method: post\n  operationId: revise_custom_game\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/gift/export\n  method: get\n  operationId: export_gift\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/preview/{previewToken}\n  method: get\n  operationId: get_private_preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/playablegift-com/agentic-access/playablegift-com-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Company
- Gaming
- Artificial Intelligence
- Personalization
- Web
---
