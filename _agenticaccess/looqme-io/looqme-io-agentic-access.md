---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: looqme-io-authentication-api-openapi.yml
  format: yaml
  label: LOOQME Authentication API
  slug: looqme-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-authentication-api-openapi.yml
- filename: looqme-io-search-api-openapi.yml
  format: yaml
  label: LOOQME Search API
  slug: looqme-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-search-api-openapi.yml
- filename: looqme-io-usage-api-openapi.yml
  format: yaml
  label: LOOQME Usage API
  slug: looqme-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-usage-api-openapi.yml
consequence_counts:
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LOOQME Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'LOOQME exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LOOQME
provider_slug: looqme-io
slug: looqme-io-agentic-access
source_filename: looqme-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/looqme-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 4\n    connected: 1\n  by_consequence:\n    write: 4\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/login/\n  method: post\n  operationId: auth_login_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/logout/\n  method: post\n  operationId: auth_logout_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search/media/\n  method: post\n  operationId: search_media_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search/sn/\n  method: post\n  operationId: search_sn_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage/\n  method: get\n  operationId:\
  \ usage_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/looqme-io/agentic-access/looqme-io-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Company
- Media Monitoring
- Social Listening
- Brand Monitoring
- Search
- MCP
- Ukraine
---
