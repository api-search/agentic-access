---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: tokcloner-com-clones-api-openapi.yml
  format: yaml
  label: TokCloner Clones API
  slug: tokcloner-com-clones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokcloner-com/openapi/tokcloner-com-clones-api-openapi.yml
- filename: tokcloner-com-credits-api-openapi.yml
  format: yaml
  label: TokCloner Credits API
  slug: tokcloner-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokcloner-com/openapi/tokcloner-com-credits-api-openapi.yml
- filename: tokcloner-com-models-api-openapi.yml
  format: yaml
  label: TokCloner Models API
  slug: tokcloner-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokcloner-com/openapi/tokcloner-com-models-api-openapi.yml
consequence_counts:
  physical: 2
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TokCloner Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/clones
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/clones
operation_count: 10
overview: 'TokCloner exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TokCloner
provider_slug: tokcloner-com
slug: tokcloner-com-agentic-access
source_filename: tokcloner-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/openapi.json, openapi/tokcloner-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clones\n\
  \  method: get\n  operationId: listClones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clones\n  method: post\n  operationId: clonePost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clones/{id}\n  method: get\n  operationId: getCloneStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clones\n  method: get\n  operationId: listClones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clones\n  method: post\n  operationId: clonePost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clones/{id}\n  method: get\n  operationId: getCloneStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tokcloner-com/agentic-access/tokcloner-com-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Artificial Intelligence
- Marketing
- Social Media
- Automation
- Video
---
