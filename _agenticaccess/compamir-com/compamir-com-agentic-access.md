---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: compamir-com-conflicts-api-openapi.yml
  format: yaml
  label: COMPAMIR Conflicts API
  slug: compamir-com-conflicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compamir-com/openapi/compamir-com-conflicts-api-openapi.yml
- filename: compamir-com-events-api-openapi.yml
  format: yaml
  label: COMPAMIR Events API
  slug: compamir-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compamir-com/openapi/compamir-com-events-api-openapi.yml
- filename: compamir-com-keys-api-openapi.yml
  format: yaml
  label: COMPAMIR Keys API
  slug: compamir-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compamir-com/openapi/compamir-com-keys-api-openapi.yml
- filename: compamir-com-meta-api-openapi.yml
  format: yaml
  label: COMPAMIR Meta API
  slug: compamir-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compamir-com/openapi/compamir-com-meta-api-openapi.yml
consequence_counts:
  read: 4
  safety-critical: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: COMPAMIR Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/keys/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/keys/rotate
operation_count: 6
overview: 'COMPAMIR exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: COMPAMIR
provider_slug: compamir-com
slug: compamir-com-agentic-access
source_filename: compamir-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/compamir-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conflicts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/rotate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/revoke\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/compamir-com/agentic-access/compamir-com-agentic-access.yml
summary_line: 6 operations · 2 acting · 2 human-in-the-loop
tags:
- Company
- News
- Media Monitoring
- Fact Comparison
- MCP
- AI Agents
- Japanese
- REST API
---
