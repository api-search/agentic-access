---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: urgentvisa-org-destinations-api-openapi.yml
  format: yaml
  label: UrgentVisa Destinations API
  slug: urgentvisa-org-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-destinations-api-openapi.yml
- filename: urgentvisa-org-extension-api-openapi.yml
  format: yaml
  label: UrgentVisa Extension API
  slug: urgentvisa-org-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-extension-api-openapi.yml
- filename: urgentvisa-org-nationalities-api-openapi.yml
  format: yaml
  label: UrgentVisa Nationalities API
  slug: urgentvisa-org-nationalities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-nationalities-api-openapi.yml
- filename: urgentvisa-org-passport-api-openapi.yml
  format: yaml
  label: UrgentVisa Passport API
  slug: urgentvisa-org-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-passport-api-openapi.yml
- filename: urgentvisa-org-visa-api-openapi.yml
  format: yaml
  label: UrgentVisa Visa API
  slug: urgentvisa-org-visa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-visa-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: UrgentVisa Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'UrgentVisa exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: UrgentVisa
provider_slug: urgentvisa-org
slug: urgentvisa-org-agentic-access
source_filename: urgentvisa-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/openapi.json, openapi/urgentvisa-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/visa\n  method: get\n  operationId: getVisa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extension\n  method: get\n  operationId: getExtension\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nationalities\n  method: get\n  operationId:\
  \ listNationalities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/destinations\n  method: get\n  operationId: listDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/passport\n  method: get\n  operationId: getPassportPower\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/visa\n  method: get\n  operationId: getVisa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extension\n  method: get\n  operationId: getExtension\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/nationalities\n  method: get\n  operationId: listNationalities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/destinations\n  method: get\n  operationId: listDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/passport\n  method: get\n  operationId: getPassportPower\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/urgentvisa-org/agentic-access/urgentvisa-org-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Travel
- Visa
- Emergency
- Platform
---
