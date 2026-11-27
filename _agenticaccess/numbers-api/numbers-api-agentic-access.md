---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: numbers-api-date-api-openapi.yml
  format: yaml
  label: Numbers API Date API
  slug: numbers-api-date-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-api/openapi/numbers-api-date-api-openapi.yml
- filename: numbers-api-math-api-openapi.yml
  format: yaml
  label: Numbers API Math API
  slug: numbers-api-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-api/openapi/numbers-api-math-api-openapi.yml
- filename: numbers-api-numbers-api-api-openapi.yml
  format: yaml
  label: Numbers API Numbers API
  slug: numbers-api-numbers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-api/openapi/numbers-api-numbers-api-api-openapi.yml
- filename: numbers-api-random-api-openapi.yml
  format: yaml
  label: Numbers API Random API
  slug: numbers-api-random-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-api/openapi/numbers-api-random-api-openapi.yml
- filename: numbers-api-trivia-api-openapi.yml
  format: yaml
  label: Numbers API Trivia API
  slug: numbers-api-trivia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-api/openapi/numbers-api-trivia-api-openapi.yml
- filename: numbers-api-year-api-openapi.yml
  format: yaml
  label: Numbers API Year API
  slug: numbers-api-year-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-api/openapi/numbers-api-year-api-openapi.yml
- filename: numbers-api-batch-api-openapi.yml
  format: yaml
  label: Numbers API Batch API
  slug: numbers-api-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-api/openapi/numbers-api-batch-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Numbers API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Numbers API exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Numbers API
provider_slug: numbers-api
slug: numbers-api-agentic-access
source_filename: numbers-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/numbers-api-batch-api-openapi.yml, openapi/numbers-api-date-api-openapi.yml,\n  openapi/numbers-api-math-api-openapi.yml, openapi/numbers-api-numbers-api-api-openapi.yml,\n  openapi/numbers-api-random-api-openapi.yml, openapi/numbers-api-trivia-api-openapi.yml, openapi/numbers-api-year-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /{numberRange}/batch\n  method: get\n  operationId: getBatchFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /{month}/{day}/date\n  method: get\n  operationId: getDateFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{number}/math\n  method: get\n  operationId: getMathFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{number}\n  method: get\n  operationId: getNumberFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /random/trivia\n  method: get\n  operationId: getRandomTriviaFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /random/math\n  method: get\n  operationId: getRandomMathFact\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /random/year\n  method: get\n  operationId: getRandomYearFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /random/date\n  method: get\n  operationId: getRandomDateFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{number}/trivia\n  method: get\n  operationId: getTriviaFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{number}/year\n  method: get\n  operationId: getYearFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/numbers-api/agentic-access/numbers-api-agentic-access.yml
summary_line: 10 operations
tags:
- Numbers
- Trivia
- Math
- Facts
- Education
- Free
- No Auth
---
