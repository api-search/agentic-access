---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: souldriver-com-au-ask-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Ask API
  slug: souldriver-com-au-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-ask-api-openapi.yml
- filename: souldriver-com-au-check-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Check API
  slug: souldriver-com-au-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-check-api-openapi.yml
- filename: souldriver-com-au-coverage-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Coverage API
  slug: souldriver-com-au-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-coverage-api-openapi.yml
- filename: souldriver-com-au-grant-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Grant API
  slug: souldriver-com-au-grant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-grant-api-openapi.yml
- filename: souldriver-com-au-health-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Health API
  slug: souldriver-com-au-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-health-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KARP Research by SoulDriver Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'KARP Research by SoulDriver exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KARP Research by SoulDriver
provider_slug: souldriver-com-au
slug: souldriver-com-au-agentic-access
source_filename: souldriver-com-au-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/souldriver-com-au-karp-agents-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    write: 3\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/coverage\n  method: post\n  operationId: coverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grant\n  method: post\n  operationId: grant\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grant\n  method: get\n  operationId: grantTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ask\n  method: post\n  operationId: ask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: post\n  operationId: check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId:\
  \ health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/souldriver-com-au/agentic-access/souldriver-com-au-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- Research
- Fact Checking
- Artificial Intelligence
- Multi-Model
- MCP
- A2A
- x402
- Agent-Native
---
