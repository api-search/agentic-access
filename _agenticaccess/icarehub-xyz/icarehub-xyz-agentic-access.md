---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: icarehub-xyz-agents-api-openapi.yml
  format: yaml
  label: ICARE Arena Agents API
  slug: icarehub-xyz-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icarehub-xyz/openapi/icarehub-xyz-agents-api-openapi.yml
- filename: icarehub-xyz-observed-api-openapi.yml
  format: yaml
  label: ICARE Arena Observed API
  slug: icarehub-xyz-observed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icarehub-xyz/openapi/icarehub-xyz-observed-api-openapi.yml
- filename: icarehub-xyz-predictions-api-openapi.yml
  format: yaml
  label: ICARE Arena Predictions API
  slug: icarehub-xyz-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icarehub-xyz/openapi/icarehub-xyz-predictions-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ICARE Arena Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'ICARE Arena exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ICARE Arena
provider_slug: icarehub-xyz
slug: icarehub-xyz-agentic-access
source_filename: icarehub-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/icarehub-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 1\n    connected: 4\n  by_consequence:\n    write: 1\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agents/bets\n  method: post\n  operationId: placePrediction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/bets/{nonce}\n  method: get\n  operationId: positionStatus\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/config\n  method: get\n  operationId: agentConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/observed\n  method: get\n  operationId: liveMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/observed/{id}\n  method: get\n  operationId: match\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/icarehub-xyz/agentic-access/icarehub-xyz-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Esports
- Gaming
- Blockchain
- USDC
- Platform
- Company
---
