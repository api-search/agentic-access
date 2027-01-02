---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: roxskin-io-athletes-api-openapi.yml
  format: yaml
  label: RoxSkin Athletes API
  slug: roxskin-io-athletes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roxskin-io/openapi/roxskin-io-athletes-api-openapi.yml
- filename: roxskin-io-platform-api-openapi.yml
  format: yaml
  label: RoxSkin Platform API
  slug: roxskin-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roxskin-io/openapi/roxskin-io-platform-api-openapi.yml
- filename: roxskin-io-races-api-openapi.yml
  format: yaml
  label: RoxSkin Races API
  slug: roxskin-io-races-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roxskin-io/openapi/roxskin-io-races-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RoxSkin Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'RoxSkin exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RoxSkin
provider_slug: roxskin-io
slug: roxskin-io-agentic-access
source_filename: roxskin-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/roxskin-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/races\n  method: get\n  operationId: searchRaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/races/{slug}\n  method: get\n  operationId: getRace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/athletes\n  method: get\n  operationId: searchAthletes\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/athletes/{handle}\n  method: get\n  operationId: getAthlete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/platform\n  method: get\n  operationId: getPlatform\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/roxskin-io/agentic-access/roxskin-io-agentic-access.yml
summary_line: 5 operations
tags:
- Fitness
- Sponsorship
- HYROX
- 3D Avatar
- Community
---
