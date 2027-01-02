---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: pirateskills-com-discovery-api-openapi.yml
  format: yaml
  label: Pirate Skills Discovery API
  slug: pirateskills-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirateskills-com/openapi/pirateskills-com-discovery-api-openapi.yml
- filename: pirateskills-com-public-tools-api-openapi.yml
  format: yaml
  label: Pirate Skills Public tools API
  slug: pirateskills-com-public-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirateskills-com/openapi/pirateskills-com-public-tools-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pirate Skills Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Pirate Skills exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pirate Skills
provider_slug: pirateskills-com
slug: pirateskills-com-agentic-access
source_filename: pirateskills-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pirateskills-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/agent/v1/tools\n  method: get\n  operationId: list_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email\n    - openid\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/agent/v1/tools/search_knowledge\n  method: post\n  operationId: search_knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    -\
  \ email\n    - openid\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/agent/v1/tools/list_events\n  method: post\n  operationId: list_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email\n    - openid\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pirateskills-com/agentic-access/pirateskills-com-agentic-access.yml
summary_line: 3 operations
tags:
- Growth Marketing
- Startups
- Community
- Education
- Germany
---
