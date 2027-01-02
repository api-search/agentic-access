---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: curbi-io-check-api-openapi.yml
  format: yaml
  label: Curbi Check API
  slug: curbi-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-check-api-openapi.yml
- filename: curbi-io-budget-api-openapi.yml
  format: yaml
  label: Curbi Budget API
  slug: curbi-io-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-budget-api-openapi.yml
- filename: curbi-io-check-records-api-openapi.yml
  format: yaml
  label: Curbi Check Records API
  slug: curbi-io-check-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-check-records-api-openapi.yml
- filename: curbi-io-usage-api-openapi.yml
  format: yaml
  label: Curbi Usage API
  slug: curbi-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-usage-api-openapi.yml
- filename: curbi-io-well-known-api-openapi.yml
  format: yaml
  label: Curbi .well Known API
  slug: curbi-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-well-known-api-openapi.yml
consequence_counts:
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Curbi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Curbi exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Curbi
provider_slug: curbi-io
slug: curbi-io-agentic-access
source_filename: curbi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/curbi-io-check-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /.well-known/curbi-receipt-keys.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/budget\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check-records\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/curbi-io/agentic-access/curbi-io-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Company
- AI Agents
- Policy Checks
- Guardrails
- Verification
- MCP
- Developer Tools
- Receipts
---
