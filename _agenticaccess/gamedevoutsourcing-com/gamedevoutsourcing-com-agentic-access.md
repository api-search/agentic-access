---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: gamedevoutsourcing-com-directory-api-openapi.yml
  format: yaml
  label: GameDev Outsourcing Directory API
  slug: gamedevoutsourcing-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamedevoutsourcing-com/openapi/gamedevoutsourcing-com-directory-api-openapi.yml
- filename: gamedevoutsourcing-com-guidance-api-openapi.yml
  format: yaml
  label: GameDev Outsourcing Guidance API
  slug: gamedevoutsourcing-com-guidance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamedevoutsourcing-com/openapi/gamedevoutsourcing-com-guidance-api-openapi.yml
- filename: gamedevoutsourcing-com-meta-api-openapi.yml
  format: yaml
  label: GameDev Outsourcing Meta API
  slug: gamedevoutsourcing-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamedevoutsourcing-com/openapi/gamedevoutsourcing-com-meta-api-openapi.yml
- filename: gamedevoutsourcing-com-studios-api-openapi.yml
  format: yaml
  label: GameDev Outsourcing Studios API
  slug: gamedevoutsourcing-com-studios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamedevoutsourcing-com/openapi/gamedevoutsourcing-com-studios-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GameDev Outsourcing Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'GameDev Outsourcing exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GameDev Outsourcing
provider_slug: gamedevoutsourcing-com
slug: gamedevoutsourcing-com-agentic-access
source_filename: gamedevoutsourcing-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gamedevoutsourcing-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/studios\n  method: get\n  operationId: searchStudios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/studios/{slug}\n  method:\
  \ get\n  operationId: getStudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/statistics\n  method: get\n  operationId: getDirectoryStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/rankings\n  method: get\n  operationId: listRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/rankings/{slug}\n  method: get\n  operationId: getRanking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/answers\n  method: get\n  operationId: listAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/answers/{slug}\n  method: get\n  operationId: getAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/cost-estimate\n  method: get\n  operationId: estimateCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gamedevoutsourcing-com/agentic-access/gamedevoutsourcing-com-agentic-access.yml
summary_line: 10 operations
tags:
- game development outsourcing
- studio directory
- art services
- programming services
- QA Testing
- console development
---
