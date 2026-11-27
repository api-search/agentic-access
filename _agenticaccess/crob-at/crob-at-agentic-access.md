---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: crob-at-account-api-openapi.yml
  format: yaml
  label: crob.at Account API
  slug: crob-at-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-account-api-openapi.yml
- filename: crob-at-feedback-api-openapi.yml
  format: yaml
  label: crob.at Feedback API
  slug: crob-at-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-feedback-api-openapi.yml
- filename: crob-at-generation-api-openapi.yml
  format: yaml
  label: crob.at Generation API
  slug: crob-at-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-generation-api-openapi.yml
- filename: crob-at-reference-api-openapi.yml
  format: yaml
  label: crob.at Reference API
  slug: crob-at-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-reference-api-openapi.yml
- filename: crob-at-teams-api-openapi.yml
  format: yaml
  label: crob.at Teams API
  slug: crob-at-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crob-at/openapi/crob-at-teams-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: crob.at Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/feedback
operation_count: 10
overview: 'crob.at exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: crob.at
provider_slug: crob-at
slug: crob-at-agentic-access
source_filename: crob-at-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/crob-at-account-api-openapi.yml, openapi/crob-at-feedback-api-openapi.yml, openapi/crob-at-generation-api-openapi.yml,\n  openapi/crob-at-reference-api-openapi.yml, openapi/crob-at-teams-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/me\n  method: get\n  operationId: getCurrentUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/showdown/assertion\n  method: post\n  operationId: createShowdownAssertion\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/random-team/{format}\n  method: get\n  operationId: generateRandomTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/random-team/{format}/save\n  method: post\n  operationId: saveRandomTeam\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/samples/{tier}\n  method: get\n  operationId: listSampleTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/type-chart-data\n  method: get\n  operationId: getTypeChartData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/team/{slug}\n  method: get\n  operationId: getTeamBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/team/{slug}/{teamSlug}\n  method: get\n  operationId: getTeamInPasteBySlug\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/team\n  method: post\n  operationId: createTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/crob-at/agentic-access/crob-at-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Gaming
- Esports
- Pokemon
- Pokemon Showdown
- Team Building
- Content Rendering
- Developer Tools
- REST API
---
