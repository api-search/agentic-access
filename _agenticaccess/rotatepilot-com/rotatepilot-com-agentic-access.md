---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: rotatepilot-com-meta-api-openapi.yml
  format: yaml
  label: Rotate Meta API
  slug: rotatepilot-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotatepilot-com/openapi/rotatepilot-com-meta-api-openapi.yml
- filename: rotatepilot-com-reference-api-openapi.yml
  format: yaml
  label: Rotate Reference API
  slug: rotatepilot-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotatepilot-com/openapi/rotatepilot-com-reference-api-openapi.yml
- filename: rotatepilot-com-training-api-openapi.yml
  format: yaml
  label: Rotate Training API
  slug: rotatepilot-com-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotatepilot-com/openapi/rotatepilot-com-training-api-openapi.yml
- filename: rotatepilot-com-weather-api-openapi.yml
  format: yaml
  label: Rotate Weather API
  slug: rotatepilot-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotatepilot-com/openapi/rotatepilot-com-weather-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rotate Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Rotate exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rotate
provider_slug: rotatepilot-com
slug: rotatepilot-com-agentic-access
source_filename: rotatepilot-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rotatepilot-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/metar\n  method: get\n  operationId: getMetar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/airport/{icao}\n  method: get\n  operationId: getAirport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/aircraft/{slug}\n  method: get\n  operationId: getAircraft\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/glossary/{term}\n  method: get\n  operationId: getGlossaryTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/question\n  method: get\n  operationId: getQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quiz-of-day\n  method: get\n  operationId: getQuizOfDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quote\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/info\n  method: get\n  operationId: getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rotatepilot-com/agentic-access/rotatepilot-com-agentic-access.yml
summary_line: 9 operations
tags:
- Aviation
- Education
- Training
- Careers
- Pilot
---
