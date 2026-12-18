---
acting_count: 0
action_class_counts:
  connected: 2
api_specs:
- filename: general-learning-resources-api-openapi.yml
  format: yaml
  label: General Learning Resources API
  slug: general-learning-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-learning/openapi/general-learning-resources-api-openapi.yml
consequence_counts:
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: General Learning Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'General Learning exposes 2 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: General Learning
provider_slug: general-learning
slug: general-learning-agentic-access
source_filename: general-learning-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/general-learning-mathsgenie-openapi.yml, openapi/general-learning-revisiondojo-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 2\n  by_consequence:\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/v1/resources\n  method: get\n  operationId: listPublicResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/resources\n  method: get\n  operationId: listRevisionDojoResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/general-learning/agentic-access/general-learning-agentic-access.yml
summary_line: 2 operations
tags:
- Company
- Education
- EdTech
- Artificial Intelligence
- AI Tutoring
- Test Preparation
- Y Combinator
---
