---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: sanctionsai-dev-dashboard-api-openapi.yml
  format: yaml
  label: Sanctions AI Dashboard API
  slug: sanctionsai-dev-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-dashboard-api-openapi.yml
- filename: sanctionsai-dev-health-api-openapi.yml
  format: yaml
  label: Sanctions AI Health API
  slug: sanctionsai-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-health-api-openapi.yml
- filename: sanctionsai-dev-kya-api-openapi.yml
  format: yaml
  label: Sanctions AI Kya API
  slug: sanctionsai-dev-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-kya-api-openapi.yml
- filename: sanctionsai-dev-risk-api-openapi.yml
  format: yaml
  label: Sanctions AI Risk API
  slug: sanctionsai-dev-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-risk-api-openapi.yml
- filename: sanctionsai-dev-sanctions-api-openapi.yml
  format: yaml
  label: Sanctions AI Sanctions API
  slug: sanctionsai-dev-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-sanctions-api-openapi.yml
- filename: sanctionsai-dev-x402-api-openapi.yml
  format: yaml
  label: Sanctions AI X402 API
  slug: sanctionsai-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-x402-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sanctions AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /risk
operation_count: 6
overview: 'Sanctions AI exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sanctions AI
provider_slug: sanctionsai-dev
slug: sanctionsai-dev-agentic-access
source_filename: sanctionsai-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/sanctionsai-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /sanctions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/sanctions\n  method: get\n  operationId: x402SanctionsCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /risk\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kya\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/logs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sanctionsai-dev/agentic-access/sanctionsai-dev-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Company
- Artificial Intelligence
- Payments
- Compliance
- OFAC
- Screening
---
