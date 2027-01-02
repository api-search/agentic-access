---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: renacerpsicologico-com-blog-api-openapi.yml
  format: yaml
  label: Renacer Psicológico Blog API
  slug: renacerpsicologico-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renacerpsicologico-com/openapi/renacerpsicologico-com-blog-api-openapi.yml
- filename: renacerpsicologico-com-health-api-openapi.yml
  format: yaml
  label: Renacer Psicológico Health API
  slug: renacerpsicologico-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renacerpsicologico-com/openapi/renacerpsicologico-com-health-api-openapi.yml
- filename: renacerpsicologico-com-info-api-openapi.yml
  format: yaml
  label: Renacer Psicológico Info API
  slug: renacerpsicologico-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renacerpsicologico-com/openapi/renacerpsicologico-com-info-api-openapi.yml
- filename: renacerpsicologico-com-services-api-openapi.yml
  format: yaml
  label: Renacer Psicológico Services API
  slug: renacerpsicologico-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renacerpsicologico-com/openapi/renacerpsicologico-com-services-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Renacer Psicológico Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Renacer Psicológico exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Renacer Psicológico
provider_slug: renacerpsicologico-com
slug: renacerpsicologico-com-agentic-access
source_filename: renacerpsicologico-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/renacerpsicologico-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  operationId: getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services\n  method: get\n  operationId: getServices\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog\n  method: get\n  operationId: getBlogHubs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/renacerpsicologico-com/agentic-access/renacerpsicologico-com-agentic-access.yml
summary_line: 4 operations
tags:
- Psychology
- Telehealth
- Therapy
- Mental Health
- Online-Services
---
