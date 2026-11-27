---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: genko-me-contents-api-openapi.yml
  format: yaml
  label: genko.me Contents API
  slug: genko-me-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genko-me/openapi/genko-me-contents-api-openapi.yml
- filename: genko-me-schema-api-openapi.yml
  format: yaml
  label: genko.me Schema API
  slug: genko-me-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genko-me/openapi/genko-me-schema-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: genko.me Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'genko.me exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: genko.me
provider_slug: genko-me
slug: genko-me-agentic-access
source_filename: genko-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/genko-me-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /{workspace}/_schema\n  method: get\n  operationId: getWorkspaceSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{workspace}/{endpoint}\n  method: get\n  operationId: getContents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{workspace}/_views/{endpoint}\n  method: get\n\
  \  operationId: getContentViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{workspace}/{endpoint}/{contentId}\n  method: get\n  operationId: getContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/genko-me/agentic-access/genko-me-agentic-access.yml
summary_line: 4 operations
tags:
- Headless CMS
- Content Management
- Japanese
- Software-as-a-Service
---
