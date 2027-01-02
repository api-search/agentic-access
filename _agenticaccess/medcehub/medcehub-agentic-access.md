---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: medcehub-conferences-api-openapi.yml
  format: yaml
  label: MedCE Hub Conferences API
  slug: medcehub-conferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medcehub/openapi/medcehub-conferences-api-openapi.yml
- filename: medcehub-reference-api-openapi.yml
  format: yaml
  label: MedCE Hub Reference API
  slug: medcehub-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medcehub/openapi/medcehub-reference-api-openapi.yml
- filename: medcehub-requirements-api-openapi.yml
  format: yaml
  label: MedCE Hub Requirements API
  slug: medcehub-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medcehub/openapi/medcehub-requirements-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MedCE Hub Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'MedCE Hub exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MedCE Hub
provider_slug: medcehub
slug: medcehub-agentic-access
source_filename: medcehub-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/medcehub-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /index.json\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conferences.json\n  method: get\n  operationId: listConferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conferences/{id}.json\n  method: get\n  operationId: getConference\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requirements.json\n  method: get\n  operationId: listRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requirements/{profession}/{state}.json\n  method: get\n  operationId: getRequirement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /professions.json\n  method: get\n  operationId: listProfessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /specialties.json\n  method: get\n  operationId: listSpecialties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /states.json\n  method: get\n  operationId: listStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics.json\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credit-types.json\n  method: get\n  operationId: listCreditTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/medcehub/agentic-access/medcehub-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Healthcare
- Education
- Conferences
- Directory
---
