---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: negativeev-com-a2a-api-openapi.yml
  format: yaml
  label: NegativeEV A2a API
  slug: negativeev-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-a2a-api-openapi.yml
- filename: negativeev-com-keys-api-openapi.yml
  format: yaml
  label: NegativeEV Keys API
  slug: negativeev-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-keys-api-openapi.yml
- filename: negativeev-com-mcp-api-openapi.yml
  format: yaml
  label: NegativeEV MCP API
  slug: negativeev-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-mcp-api-openapi.yml
- filename: negativeev-com-slate-api-openapi.yml
  format: yaml
  label: NegativeEV Slate API
  slug: negativeev-com-slate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-slate-api-openapi.yml
- filename: negativeev-com-usage-api-openapi.yml
  format: yaml
  label: NegativeEV Usage API
  slug: negativeev-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-usage-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: NegativeEV Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /keys/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
operation_count: 7
overview: 'NegativeEV exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 2 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NegativeEV
provider_slug: negativeev-com
slug: negativeev-com-agentic-access
source_filename: negativeev-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/negativeev-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    write: 2\n    read: 3\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/revoke\n  method: post\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /slate\n  method: get\n  operationId: getSlate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callMcp\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: sendA2aMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/negativeev-com/agentic-access/negativeev-com-agentic-access.yml
summary_line: 7 operations · 4 acting · 1 human-in-the-loop
tags:
- Sports Betting
- simulation analysis
- parlay calculator
- AI Agents
---
