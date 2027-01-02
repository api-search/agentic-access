---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: anara-account-api-openapi.yml
  format: yaml
  label: Anara Account API
  slug: anara-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anara/openapi/anara-account-api-openapi.yml
- filename: anara-health-api-openapi.yml
  format: yaml
  label: Anara Health API
  slug: anara-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anara/openapi/anara-health-api-openapi.yml
- filename: anara-keys-api-openapi.yml
  format: yaml
  label: Anara Keys API
  slug: anara-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anara/openapi/anara-keys-api-openapi.yml
- filename: anara-papers-api-openapi.yml
  format: yaml
  label: Anara Papers API
  slug: anara-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anara/openapi/anara-papers-api-openapi.yml
consequence_counts:
  read: 3
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Anara Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/keys/current/revoke
operation_count: 7
overview: 'Anara exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Anara
provider_slug: anara
slug: anara-agentic-access
source_filename: anara-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/anara-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resolve\n  method: post\n  operationId: papers.lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: papers.search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/total\n  method: post\n  operationId: papers.total\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/current\n  method: get\n  operationId: keys.current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /v1/keys/current/revoke\n  method: post\n  operationId: keys.revokeCurrent\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/account/balance\n  method: get\n  operationId: account.balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/anara/agentic-access/anara-agentic-access.yml
summary_line: 7 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Research
- Academic Literature
- Citations
- Science
- Knowledge Management
- MCP
---
