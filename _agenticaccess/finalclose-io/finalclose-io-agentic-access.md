---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: finalclose-io-funds-api-openapi.yml
  format: yaml
  label: Final Close Funds API
  slug: finalclose-io-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finalclose-io/openapi/finalclose-io-funds-api-openapi.yml
- filename: finalclose-io-lps-api-openapi.yml
  format: yaml
  label: Final Close Lps API
  slug: finalclose-io-lps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finalclose-io/openapi/finalclose-io-lps-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Final Close Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Final Close exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Final Close
provider_slug: finalclose-io
slug: finalclose-io-agentic-access
source_filename: finalclose-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/finalclose-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /lps\n  method: get\n  operationId: searchLps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lps/{id}\n  method: get\n  operationId: getLp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funds\n  method: get\n  operationId: listFunds\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funds/{id}\n  method: get\n  operationId: getFund\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/finalclose-io/agentic-access/finalclose-io-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Venture Capital
- Limited Partners
- Fundraising
- Private Equity
- Investor Data
- MCP
---
