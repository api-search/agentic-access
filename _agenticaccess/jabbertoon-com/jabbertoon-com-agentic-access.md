---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 9
api_specs:
- filename: jabbertoon-com-build-api-openapi.yml
  format: yaml
  label: Jabbertoon Build API
  slug: jabbertoon-com-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-build-api-openapi.yml
- filename: jabbertoon-com-get-guide-api-openapi.yml
  format: yaml
  label: Jabbertoon Get Guide API
  slug: jabbertoon-com-get-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-get-guide-api-openapi.yml
- filename: jabbertoon-com-get-move-api-openapi.yml
  format: yaml
  label: Jabbertoon Get Move API
  slug: jabbertoon-com-get-move-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-get-move-api-openapi.yml
- filename: jabbertoon-com-list-characters-api-openapi.yml
  format: yaml
  label: Jabbertoon List Characters API
  slug: jabbertoon-com-list-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-list-characters-api-openapi.yml
- filename: jabbertoon-com-list-moves-api-openapi.yml
  format: yaml
  label: Jabbertoon List Moves API
  slug: jabbertoon-com-list-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-list-moves-api-openapi.yml
- filename: jabbertoon-com-make-cartoon-api-openapi.yml
  format: yaml
  label: Jabbertoon Make Cartoon API
  slug: jabbertoon-com-make-cartoon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-make-cartoon-api-openapi.yml
- filename: jabbertoon-com-read-blueprint-api-openapi.yml
  format: yaml
  label: Jabbertoon Read Blueprint API
  slug: jabbertoon-com-read-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-read-blueprint-api-openapi.yml
- filename: jabbertoon-com-report-problem-api-openapi.yml
  format: yaml
  label: Jabbertoon Report Problem API
  slug: jabbertoon-com-report-problem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-report-problem-api-openapi.yml
- filename: jabbertoon-com-share-link-api-openapi.yml
  format: yaml
  label: Jabbertoon Share Link API
  slug: jabbertoon-com-share-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-share-link-api-openapi.yml
- filename: jabbertoon-com-validate-api-openapi.yml
  format: yaml
  label: Jabbertoon Validate API
  slug: jabbertoon-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jabbertoon-com/openapi/jabbertoon-com-validate-api-openapi.yml
consequence_counts:
  read: 9
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jabbertoon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Jabbertoon exposes 14 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jabbertoon
provider_slug: jabbertoon-com
slug: jabbertoon-com-agentic-access
source_filename: jabbertoon-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/jabbertoon-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 5\n    connected: 9\n  by_consequence:\n    write: 5\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/make_cartoon\n  method: post\n  operationId: make_cartoon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/get_guide\n  method: get\n  operationId: get_guide\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/get_guide\n  method: post\n  operationId: get_guide_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/list_moves\n  method: get\n  operationId: list_moves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/list_moves\n  method: post\n  operationId: list_moves_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/list_characters\n  method: get\n  operationId: list_characters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/list_characters\n \
  \ method: post\n  operationId: list_characters_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/get_move\n  method: get\n  operationId: get_move\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/get_move\n  method: post\n  operationId: get_move_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validate\n  method: post\n  operationId: validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/share_link\n  method: post\n  operationId: share_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/build\n  method: post\n  operationId: build\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/read_blueprint\n  method: post\n  operationId: read_blueprint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report_problem\n  method: post\n  operationId: report_problem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/jabbertoon-com/agentic-access/jabbertoon-com-agentic-access.yml
summary_line: 14 operations · 5 acting
tags:
- 3D
- Animation
- Cartoon
- Game Engine
- Free Software
---
