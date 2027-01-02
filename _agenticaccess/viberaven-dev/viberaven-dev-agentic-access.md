---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: viberaven-dev-github-stars-api-openapi.yml
  format: yaml
  label: VibeRaven Github Stars API
  slug: viberaven-dev-github-stars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-github-stars-api-openapi.yml
- filename: viberaven-dev-p-api-openapi.yml
  format: yaml
  label: VibeRaven P API
  slug: viberaven-dev-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-p-api-openapi.yml
- filename: viberaven-dev-proofs-api-openapi.yml
  format: yaml
  label: VibeRaven Proofs API
  slug: viberaven-dev-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-proofs-api-openapi.yml
- filename: viberaven-dev-reports-api-openapi.yml
  format: yaml
  label: VibeRaven Reports API
  slug: viberaven-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-reports-api-openapi.yml
- filename: viberaven-dev-well-known-api-openapi.yml
  format: yaml
  label: VibeRaven .well Known API
  slug: viberaven-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-well-known-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VibeRaven Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'VibeRaven exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VibeRaven
provider_slug: viberaven-dev
slug: viberaven-dev-agentic-access
source_filename: viberaven-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/viberaven-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/mcp/server-card.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/security.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/github-stars\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/proofs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /p/{id}/badge.svg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/viberaven-dev/agentic-access/viberaven-dev-agentic-access.yml
summary_line: 6 operations
tags:
- Artificial Intelligence
- Open Source
- Production Layer
- CLI
- Security
---
