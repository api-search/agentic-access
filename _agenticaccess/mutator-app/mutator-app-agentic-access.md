---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 13
api_specs:
- filename: mutator-app-analytics-api-openapi.yml
  format: yaml
  label: Mutator Analytics API
  slug: mutator-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-analytics-api-openapi.yml
- filename: mutator-app-approvals-api-openapi.yml
  format: yaml
  label: Mutator Approvals API
  slug: mutator-app-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-approvals-api-openapi.yml
- filename: mutator-app-assets-api-openapi.yml
  format: yaml
  label: Mutator Assets API
  slug: mutator-app-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-assets-api-openapi.yml
- filename: mutator-app-automations-api-openapi.yml
  format: yaml
  label: Mutator Automations API
  slug: mutator-app-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-automations-api-openapi.yml
- filename: mutator-app-generations-api-openapi.yml
  format: yaml
  label: Mutator Generations API
  slug: mutator-app-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-generations-api-openapi.yml
- filename: mutator-app-hooks-api-openapi.yml
  format: yaml
  label: Mutator Hooks API
  slug: mutator-app-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-hooks-api-openapi.yml
- filename: mutator-app-index-api-openapi.yml
  format: yaml
  label: Mutator Index API
  slug: mutator-app-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-index-api-openapi.yml
- filename: mutator-app-media-api-openapi.yml
  format: yaml
  label: Mutator Media API
  slug: mutator-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-media-api-openapi.yml
- filename: mutator-app-posts-api-openapi.yml
  format: yaml
  label: Mutator Posts API
  slug: mutator-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-posts-api-openapi.yml
- filename: mutator-app-runs-api-openapi.yml
  format: yaml
  label: Mutator Runs API
  slug: mutator-app-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mutator-app/openapi/mutator-app-runs-api-openapi.yml
consequence_counts:
  read: 13
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Mutator Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/hooks/{hookId}
operation_count: 19
overview: 'Mutator exposes 19 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mutator
provider_slug: mutator-app
slug: mutator-app-agentic-access
source_filename: mutator-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mutator-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 13\n    acting: 6\n  by_consequence:\n    read: 13\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1\n  method: get\n  operationId: index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations\n  method: get\n  operationId: automations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations/{automationId}/runs\n\
  \  method: get\n  operationId: runs.listForAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations/{automationId}/runs\n  method: post\n  operationId: runs.start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/runs\n  method: get\n  operationId: runs.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{runId}\n  method: get\n  operationId: runs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/media\n  method: get\n  operationId: media.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/media/{mediaId}\n  method: get\n  operationId: media.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/generations\n  method: get\n  operationId: generations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/generations\n  method: post\n  operationId: generations.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/generations/{generationId}\n  method: get\n  operationId: generations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/assets\n  method: post\n  operationId: assets.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts\n  method: get\n  operationId: posts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hooks\n  method: get\n  operationId: hooks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/hooks\n  method: post\n  operationId: hooks.subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/hooks/{hookId}\n  method: delete\n  operationId: hooks.unsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/approvals\n  method: get\n  operationId: approvals.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/approvals/{approvalId}/decide\n\
  \  method: post\n  operationId: approvals.decide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analytics\n  method: get\n  operationId: analytics.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mutator-app/agentic-access/mutator-app-agentic-access.yml
summary_line: 19 operations · 6 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Video
- UGC
- Marketing
- Platform
---
