---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: anu-harvesting-api-openapi.yml
  format: yaml
  label: Australian National University Harvesting API
  slug: anu-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anu/openapi/anu-harvesting-api-openapi.yml
- filename: anu-random-numbers-api-openapi.yml
  format: yaml
  label: Australian National University Random Numbers API
  slug: anu-random-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anu/openapi/anu-random-numbers-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Australian National University Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Australian National University exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Australian National University
provider_slug: anu
slug: anu-agentic-access
source_filename: anu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/anu-harvesting-api-openapi.yml, openapi/anu-random-numbers-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /request\n  method: get\n  operationId: oaiPmhRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /API/jsonI.php\n  method: get\n  operationId: getLegacyQuantumRandomNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n\
  \  method: get\n  operationId: getQuantumRandomNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/anu/agentic-access/anu-agentic-access.yml
summary_line: 3 operations
tags:
- University
- Higher Education
- Education
- Research
- Australia
- Group of Eight
- Research Repository
- Identity Federation
- Open Access
- Quantum
- Random Numbers
- OAI-PMH
---
