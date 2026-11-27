---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: astronomy-api-bodies-api-openapi.yml
  format: yaml
  label: Astronomy API Bodies API
  slug: astronomy-api-bodies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astronomy-api/openapi/astronomy-api-bodies-api-openapi.yml
- filename: astronomy-api-events-api-openapi.yml
  format: yaml
  label: Astronomy API Events API
  slug: astronomy-api-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astronomy-api/openapi/astronomy-api-events-api-openapi.yml
- filename: astronomy-api-search-api-openapi.yml
  format: yaml
  label: Astronomy API Search API
  slug: astronomy-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astronomy-api/openapi/astronomy-api-search-api-openapi.yml
- filename: astronomy-api-studio-api-openapi.yml
  format: yaml
  label: Astronomy API Studio API
  slug: astronomy-api-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astronomy-api/openapi/astronomy-api-studio-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Astronomy API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Astronomy API exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Astronomy API
provider_slug: astronomy-api
slug: astronomy-api-agentic-access
source_filename: astronomy-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/astronomy-api-bodies-api-openapi.yml, openapi/astronomy-api-events-api-openapi.yml,\n  openapi/astronomy-api-search-api-openapi.yml, openapi/astronomy-api-studio-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /bodies\n  method: get\n  operationId: getBodies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bodies/positions\n  method: get\n  operationId: getBodiesPositions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bodies/positions/{body}\n  method: get\n  operationId: getBodiesPositionsByBody\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /positions\n  method: get\n  operationId: getPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bodies/events/{body}\n  method: get\n  operationId: getBodiesEventsByBody\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n\
  \  method: get\n  operationId: getSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/moon-phase\n  method: post\n  operationId: postStudioMoonPhase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/star-chart\n  method: post\n  operationId: postStudioStarChart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/astronomy-api/agentic-access/astronomy-api-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Astronomy
- Celestial Data
- Space
- Moon Phases
- Star Charts
---
