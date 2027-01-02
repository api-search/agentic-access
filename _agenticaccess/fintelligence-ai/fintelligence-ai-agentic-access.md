---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: fintelligence-ai-criminal-api-openapi.yml
  format: yaml
  label: Fintelligence Criminal API
  slug: fintelligence-ai-criminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-criminal-api-openapi.yml
- filename: fintelligence-ai-peps-api-openapi.yml
  format: yaml
  label: Fintelligence PEPs API
  slug: fintelligence-ai-peps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-peps-api-openapi.yml
- filename: fintelligence-ai-query-api-openapi.yml
  format: yaml
  label: Fintelligence Query API
  slug: fintelligence-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-query-api-openapi.yml
- filename: fintelligence-ai-sanctions-api-openapi.yml
  format: yaml
  label: Fintelligence Sanctions API
  slug: fintelligence-ai-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-sanctions-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fintelligence Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Fintelligence exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fintelligence
provider_slug: fintelligence-ai
slug: fintelligence-ai-agentic-access
source_filename: fintelligence-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/fintelligence-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/criminal-data/{entity}/\n  method: get\n  operationId: criminal_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - screening\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/query-status/{secret_key}/{query_id}/\n  method: get\n  operationId: query_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/query/{secret_key}/\n  method: post\n  operationId: query_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /peps-data/{entity}/\n  method: get\n  operationId: peps_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - screening\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sanctions-data/{entity}/\n  method: get\n  operationId: sanctions_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - screening\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fintelligence-ai/agentic-access/fintelligence-ai-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- AML
- KYC
- Sanctions Screening
- PEP Screening
- Adverse Media
- Compliance
- RegTech
- MCP
---
