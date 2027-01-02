---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 12
api_specs:
- filename: rivalsweeper-com-account-api-openapi.yml
  format: yaml
  label: RivalSweeper Account API
  slug: rivalsweeper-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-account-api-openapi.yml
- filename: rivalsweeper-com-coverage-api-openapi.yml
  format: yaml
  label: RivalSweeper Coverage API
  slug: rivalsweeper-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-coverage-api-openapi.yml
- filename: rivalsweeper-com-data-request-api-openapi.yml
  format: yaml
  label: RivalSweeper Data Request API
  slug: rivalsweeper-com-data-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-data-request-api-openapi.yml
- filename: rivalsweeper-com-monitoring-api-openapi.yml
  format: yaml
  label: RivalSweeper Monitoring API
  slug: rivalsweeper-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-monitoring-api-openapi.yml
- filename: rivalsweeper-com-signals-api-openapi.yml
  format: yaml
  label: RivalSweeper Signals API
  slug: rivalsweeper-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-signals-api-openapi.yml
consequence_counts:
  read: 12
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RivalSweeper Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'RivalSweeper exposes 14 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RivalSweeper
provider_slug: rivalsweeper-com
slug: rivalsweeper-com-agentic-access
source_filename: rivalsweeper-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rivalsweeper-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 12\n    acting: 2\n  by_consequence:\n    read: 12\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/coverage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/promotions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/price\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/readiness\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/dna-competitors\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/top-urls\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/snapshot\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/alerts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data-request\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitoring/request\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/balance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rivalsweeper-com/agentic-access/rivalsweeper-com-agentic-access.yml
summary_line: 14 operations · 2 acting
tags:
- E-Commerce
- Competitive Intelligence
- Artificial Intelligence
- Pricing
- Monitoring
---
