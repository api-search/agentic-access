---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: wenbu-app-agent-api-openapi.yml
  format: yaml
  label: Wenbu Agent API
  slug: wenbu-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-agent-api-openapi.yml
- filename: wenbu-app-bazi-api-openapi.yml
  format: yaml
  label: Wenbu Bazi API
  slug: wenbu-app-bazi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-bazi-api-openapi.yml
- filename: wenbu-app-capabilities-api-openapi.yml
  format: yaml
  label: Wenbu Capabilities API
  slug: wenbu-app-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-capabilities-api-openapi.yml
- filename: wenbu-app-daily-api-openapi.yml
  format: yaml
  label: Wenbu Daily API
  slug: wenbu-app-daily-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-daily-api-openapi.yml
- filename: wenbu-app-feedback-api-openapi.yml
  format: yaml
  label: Wenbu Feedback API
  slug: wenbu-app-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-feedback-api-openapi.yml
- filename: wenbu-app-iching-api-openapi.yml
  format: yaml
  label: Wenbu Iching API
  slug: wenbu-app-iching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-iching-api-openapi.yml
- filename: wenbu-app-interpret-api-openapi.yml
  format: yaml
  label: Wenbu Interpret API
  slug: wenbu-app-interpret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-interpret-api-openapi.yml
- filename: wenbu-app-tarot-api-openapi.yml
  format: yaml
  label: Wenbu Tarot API
  slug: wenbu-app-tarot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-tarot-api-openapi.yml
- filename: wenbu-app-ziwei-api-openapi.yml
  format: yaml
  label: Wenbu Ziwei API
  slug: wenbu-app-ziwei-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-ziwei-api-openapi.yml
consequence_counts:
  read: 4
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Wenbu Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Wenbu exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wenbu
provider_slug: wenbu-app
slug: wenbu-app-agentic-access
source_filename: wenbu-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/wenbu-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 4\n    acting: 5\n  by_consequence:\n    read: 4\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/bazi\n  method: post\n  operationId: calculate_bazi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ziwei\n  method: post\n  operationId: calculate_ziwei\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/iching\n  method: post\n\
  \  operationId: cast_iching\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tarot\n  method: post\n  operationId: draw_tarot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/interpret\n  method: post\n  operationId: interpret_reading\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/agent\n  method: post\n  operationId: run_agent_turn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback\n  method: post\n  operationId: submit_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/daily\n  method: post\n  operationId: get_daily_card\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities\n  method: get\n  operationId: get_capabilities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wenbu-app/agentic-access/wenbu-app-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Astrology
- Divination
- Artificial Intelligence
- Chinese Culture
---
