---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: veridu-io-account-api-openapi.yml
  format: yaml
  label: Veridu Account API
  slug: veridu-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-account-api-openapi.yml
- filename: veridu-io-auth-api-openapi.yml
  format: yaml
  label: Veridu Auth API
  slug: veridu-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-auth-api-openapi.yml
- filename: veridu-io-health-api-openapi.yml
  format: yaml
  label: Veridu Health API
  slug: veridu-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-health-api-openapi.yml
- filename: veridu-io-reviews-api-openapi.yml
  format: yaml
  label: Veridu Reviews API
  slug: veridu-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-reviews-api-openapi.yml
- filename: veridu-io-status-api-openapi.yml
  format: yaml
  label: Veridu Status API
  slug: veridu-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-status-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Veridu Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Veridu exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Veridu
provider_slug: veridu-io
slug: veridu-io-agentic-access
source_filename: veridu-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/veridu-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/probe\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reviews\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reviews/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/tokens\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/tokens\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /account/webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/webhooks/deliveries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/veridu-io/agentic-access/veridu-io-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Artificial Intelligence
- Code Review
- Automation
- Developer Tools
- Open Source
---
