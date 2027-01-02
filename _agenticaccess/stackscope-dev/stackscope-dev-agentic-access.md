---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: stackscope-dev-breakdown-api-openapi.yml
  format: yaml
  label: stackscope-dev Breakdown API
  slug: stackscope-dev-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-breakdown-api-openapi.yml
- filename: stackscope-dev-export-api-openapi.yml
  format: yaml
  label: stackscope-dev Export API
  slug: stackscope-dev-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-export-api-openapi.yml
- filename: stackscope-dev-launches-api-openapi.yml
  format: yaml
  label: stackscope-dev Launches API
  slug: stackscope-dev-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-launches-api-openapi.yml
- filename: stackscope-dev-lookup-api-openapi.yml
  format: yaml
  label: stackscope-dev Lookup API
  slug: stackscope-dev-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-lookup-api-openapi.yml
- filename: stackscope-dev-status-api-openapi.yml
  format: yaml
  label: stackscope-dev Status API
  slug: stackscope-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-status-api-openapi.yml
- filename: stackscope-dev-tech-api-openapi.yml
  format: yaml
  label: stackscope-dev Tech API
  slug: stackscope-dev-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-tech-api-openapi.yml
- filename: stackscope-dev-trends-api-openapi.yml
  format: yaml
  label: stackscope-dev Trends API
  slug: stackscope-dev-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-trends-api-openapi.yml
- filename: stackscope-dev-watches-api-openapi.yml
  format: yaml
  label: stackscope-dev Watches API
  slug: stackscope-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-watches-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: stackscope-dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'stackscope-dev exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: stackscope-dev
provider_slug: stackscope-dev
slug: stackscope-dev-agentic-access
source_filename: stackscope-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/firstsited-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /launches\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tech\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tech/{slug}/launches\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trends\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /breakdown\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watches\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watches\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watches/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/stackscope-dev/agentic-access/stackscope-dev-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
---
