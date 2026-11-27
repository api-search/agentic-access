---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: immokit-ai-bodenrichtwert-api-openapi.yml
  format: yaml
  label: immokit-ai Bodenrichtwert API
  slug: immokit-ai-bodenrichtwert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immokit-ai/openapi/immokit-ai-bodenrichtwert-api-openapi.yml
- filename: immokit-ai-bodenwert-api-openapi.yml
  format: yaml
  label: immokit-ai Bodenwert API
  slug: immokit-ai-bodenwert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immokit-ai/openapi/immokit-ai-bodenwert-api-openapi.yml
- filename: immokit-ai-me-api-openapi.yml
  format: yaml
  label: immokit-ai Me API
  slug: immokit-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immokit-ai/openapi/immokit-ai-me-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: immokit-ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'immokit-ai exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: immokit-ai
provider_slug: immokit-ai
slug: immokit-ai-agentic-access
source_filename: immokit-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/immokit-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/bodenrichtwert\n  method: get\n  operationId: getBodenrichtwert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bodenwert\n  method: post\n  operationId: calculateBodenwert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me\n  method: get\n  operationId: getUserProfile\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/immokit-ai/agentic-access/immokit-ai-agentic-access.yml
summary_line: 3 operations
tags:
- Company
---
