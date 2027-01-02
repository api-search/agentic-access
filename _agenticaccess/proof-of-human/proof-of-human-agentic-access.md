---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: proof-of-human-sessions-api-openapi.yml
  format: yaml
  label: Proof of Human Sessions API
  slug: proof-of-human-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-sessions-api-openapi.yml
- filename: proof-of-human-tags-api-openapi.yml
  format: yaml
  label: Proof of Human Tags API
  slug: proof-of-human-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-tags-api-openapi.yml
- filename: proof-of-human-users-api-openapi.yml
  format: yaml
  label: Proof of Human Users API
  slug: proof-of-human-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-users-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Proof of Human Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Proof of Human exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Proof of Human
provider_slug: proof-of-human
slug: proof-of-human-agentic-access
source_filename: proof-of-human-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/proof-of-human-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/sessions/{sessionId}/report\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{sessionId}/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tags/{tag}/sessions\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{userId}/sessions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/proof-of-human/agentic-access/proof-of-human-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Bot Detection
- Fraud Prevention
- Human Verification
- Behavioral Biometrics
- Survey Data Quality
- Security
---
