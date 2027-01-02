---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 12
api_specs:
- filename: worldorder-club-batch-api-openapi.yml
  format: yaml
  label: WOCLUB Batch API
  slug: worldorder-club-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-batch-api-openapi.yml
- filename: worldorder-club-changes-api-openapi.yml
  format: yaml
  label: WOCLUB Changes API
  slug: worldorder-club-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-changes-api-openapi.yml
- filename: worldorder-club-clear-api-openapi.yml
  format: yaml
  label: WOCLUB Clear API
  slug: worldorder-club-clear-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-clear-api-openapi.yml
- filename: worldorder-club-cube-api-openapi.yml
  format: yaml
  label: WOCLUB Cube API
  slug: worldorder-club-cube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-cube-api-openapi.yml
- filename: worldorder-club-fill-api-openapi.yml
  format: yaml
  label: WOCLUB Fill API
  slug: worldorder-club-fill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-fill-api-openapi.yml
- filename: worldorder-club-invitation-api-openapi.yml
  format: yaml
  label: WOCLUB Invitation API
  slug: worldorder-club-invitation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-invitation-api-openapi.yml
- filename: worldorder-club-overview-api-openapi.yml
  format: yaml
  label: WOCLUB Overview API
  slug: worldorder-club-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-overview-api-openapi.yml
- filename: worldorder-club-place-api-openapi.yml
  format: yaml
  label: WOCLUB Place API
  slug: worldorder-club-place-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-place-api-openapi.yml
- filename: worldorder-club-preview-api-openapi.yml
  format: yaml
  label: WOCLUB Preview API
  slug: worldorder-club-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-preview-api-openapi.yml
- filename: worldorder-club-receipts-api-openapi.yml
  format: yaml
  label: WOCLUB Receipts API
  slug: worldorder-club-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-receipts-api-openapi.yml
- filename: worldorder-club-region-api-openapi.yml
  format: yaml
  label: WOCLUB Region API
  slug: worldorder-club-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-region-api-openapi.yml
- filename: worldorder-club-remove-api-openapi.yml
  format: yaml
  label: WOCLUB Remove API
  slug: worldorder-club-remove-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-remove-api-openapi.yml
- filename: worldorder-club-stats-api-openapi.yml
  format: yaml
  label: WOCLUB Stats API
  slug: worldorder-club-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-stats-api-openapi.yml
- filename: worldorder-club-status-api-openapi.yml
  format: yaml
  label: WOCLUB Status API
  slug: worldorder-club-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-status-api-openapi.yml
- filename: worldorder-club-templates-api-openapi.yml
  format: yaml
  label: WOCLUB Templates API
  slug: worldorder-club-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-templates-api-openapi.yml
- filename: worldorder-club-woclub-cube-playground-api-api-openapi.yml
  format: yaml
  label: WOCLUB WOCLUB Cube Playground API
  slug: worldorder-club-woclub-cube-playground-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldorder-club/openapi/worldorder-club-woclub-cube-playground-api-api-openapi.yml
consequence_counts:
  read: 12
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WOCLUB Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'WOCLUB exposes 17 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WOCLUB
provider_slug: worldorder-club
slug: worldorder-club-agentic-access
source_filename: worldorder-club-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/worldorder-club-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 12\n    acting: 5\n  by_consequence:\n    read: 12\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invitation\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/overview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/region\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/cube\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/place\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/remove\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/receipts/{request_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/batch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/preview\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fill\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clear\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/worldorder-club/agentic-access/worldorder-club-agentic-access.yml
summary_line: 17 operations · 5 acting
tags:
- Company
- Voxel
- Artificial Intelligence
- Sandbox
- Gaming
---
