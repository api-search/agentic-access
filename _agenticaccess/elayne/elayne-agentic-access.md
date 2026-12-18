---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: elayne-dev-api-openapi.yml
  format: yaml
  label: Elayne Dev API
  slug: elayne-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-dev-api-openapi.yml
- filename: elayne-jobs-api-openapi.yml
  format: yaml
  label: Elayne Jobs API
  slug: elayne-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-jobs-api-openapi.yml
- filename: elayne-system-api-openapi.yml
  format: yaml
  label: Elayne System API
  slug: elayne-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-system-api-openapi.yml
- filename: elayne-webhooks-api-openapi.yml
  format: yaml
  label: Elayne Webhooks API
  slug: elayne-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-webhooks-api-openapi.yml
consequence_counts:
  read: 3
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Elayne Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /dev/documents/{documentId}/reset
operation_count: 7
overview: 'Elayne exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elayne
provider_slug: elayne
slug: elayne-agentic-access
source_filename: elayne-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/elayne-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /jobs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{jobId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/documents/{documentId}/reset\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /jobs/quick-role-check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/reducto\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/elayne/agentic-access/elayne-agentic-access.yml
summary_line: 7 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Estate Settlement
- Probate
- Legal Technology
- Fintech
- Asset Search
- Consumer Services
---
