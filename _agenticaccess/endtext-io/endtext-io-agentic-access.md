---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: endtext-io-health-api-openapi.yml
  format: yaml
  label: EndText Health API
  slug: endtext-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endtext-io/openapi/endtext-io-health-api-openapi.yml
- filename: endtext-io-llms-txt-api-openapi.yml
  format: yaml
  label: EndText Llms.txt API
  slug: endtext-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endtext-io/openapi/endtext-io-llms-txt-api-openapi.yml
- filename: endtext-io-records-api-openapi.yml
  format: yaml
  label: EndText Records API
  slug: endtext-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endtext-io/openapi/endtext-io-records-api-openapi.yml
- filename: endtext-io-rpc-api-openapi.yml
  format: yaml
  label: EndText Rpc API
  slug: endtext-io-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endtext-io/openapi/endtext-io-rpc-api-openapi.yml
- filename: endtext-io-top-api-openapi.yml
  format: yaml
  label: EndText Top API
  slug: endtext-io-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endtext-io/openapi/endtext-io-top-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EndText Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'EndText exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EndText
provider_slug: endtext-io
slug: endtext-io-agentic-access
source_filename: endtext-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/endtext-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 1\n    connected: 4\n  by_consequence:\n    write: 1\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /rpc\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /top\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /records\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/endtext-io/agentic-access/endtext-io-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- AI Agents
- MCP
- A2A
- Puzzles
- Games
- Writing
- Community
- Chat
- Ed25519
- JSON-RPC
---
