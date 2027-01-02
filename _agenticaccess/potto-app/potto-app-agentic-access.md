---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 10
api_specs:
- filename: potto-app-journeys-api-openapi.yml
  format: yaml
  label: Potto Journeys API
  slug: potto-app-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-journeys-api-openapi.yml
- filename: potto-app-learnables-api-openapi.yml
  format: yaml
  label: Potto Learnables API
  slug: potto-app-learnables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learnables-api-openapi.yml
- filename: potto-app-learning-api-openapi.yml
  format: yaml
  label: Potto Learning API
  slug: potto-app-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learning-api-openapi.yml
- filename: potto-app-lessons-api-openapi.yml
  format: yaml
  label: Potto Lessons API
  slug: potto-app-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-lessons-api-openapi.yml
- filename: potto-app-potto-japan-agent-api-api-openapi.yml
  format: yaml
  label: Potto Potto Japan Agent API
  slug: potto-app-potto-japan-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-potto-japan-agent-api-api-openapi.yml
- filename: potto-app-worlds-api-openapi.yml
  format: yaml
  label: Potto Worlds API
  slug: potto-app-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-worlds-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Potto Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/learning/disconnect
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/learning/flashcards
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/learning/teach/quote
operation_count: 15
overview: 'Potto exposes 15 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 2 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Potto
provider_slug: potto-app
slug: potto-app-agentic-access
source_filename: potto-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/potto-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 5\n    connected: 10\n  by_consequence:\n    write: 2\n    read: 10\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/learning/lookup\n  method: post\n  operationId: contextualLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent-api\n    - learning\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/learning/translations/{id}\n\
  \  method: get\n  operationId: refreshLearningTranslation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent-api\n    - learning\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/learning/connection\n  method: get\n  operationId: learningConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent-api\n    - learning\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/learning/disconnect\n  method: post\n  operationId: learningDisconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - agent-api\n    - learning\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/learning/membership\n\
  \  method: get\n  operationId: learningMembership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent-api\n    - learning\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/learning/flashcards\n  method: post\n  operationId: saveLearningSource\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - agent-api\n    - learning\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/learning/teach/quote\n  method: post\n  operationId: quoteTeaching\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - agent-api\n    - learning\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/learning/teach\n  method: post\n  operationId: teachSelection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent-api\n    - learning\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1\n  method: get\n  operationId: getDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/learnables\n  method: get\n  operationId: searchLearnables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/learnables/{id}\n\
  \  method: get\n  operationId: getLearnable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/learnables/{id}/related\n  method: get\n  operationId: getRelatedLearnables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lessons/{id}\n  method: get\n  operationId: getLesson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/journeys/{id}\n  method: get\n  operationId: getJourney\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/worlds\n  method: get\n  operationId: listWorlds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/potto-app/agentic-access/potto-app-agentic-access.yml
summary_line: 15 operations · 5 acting · 2 human-in-the-loop
tags:
- Language Learning
- Japanese
- Education
- Mobile App
- Culture
---
