---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: harktech-co-uk-agent-api-openapi.yml
  format: yaml
  label: Hark Tech Agent API
  slug: harktech-co-uk-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-agent-api-openapi.yml
- filename: harktech-co-uk-models-api-openapi.yml
  format: yaml
  label: Hark Tech Models API
  slug: harktech-co-uk-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-models-api-openapi.yml
- filename: harktech-co-uk-quote-api-openapi.yml
  format: yaml
  label: Hark Tech Quote API
  slug: harktech-co-uk-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-quote-api-openapi.yml
- filename: harktech-co-uk-repair-service-info-api-openapi.yml
  format: yaml
  label: Hark Tech Repair Service Info API
  slug: harktech-co-uk-repair-service-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-repair-service-info-api-openapi.yml
- filename: harktech-co-uk-repair-services-api-openapi.yml
  format: yaml
  label: Hark Tech Repair Services API
  slug: harktech-co-uk-repair-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-repair-services-api-openapi.yml
- filename: harktech-co-uk-service-info-api-openapi.yml
  format: yaml
  label: Hark Tech Service Info API
  slug: harktech-co-uk-service-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-service-info-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hark Tech Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Hark Tech exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hark Tech
provider_slug: harktech-co-uk
slug: harktech-co-uk-agentic-access
source_filename: harktech-co-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/harktech-co-uk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/quote\n  method: get\n  operationId: getModelQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models/search\n  method: get\n  operationId: searchModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/service-info\n  method: get\n\
  \  operationId: getServiceInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/quote-file\n  method: post\n  operationId: quoteOwnFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/repair-services\n  method: get\n  operationId: searchRepairServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/repair-service-info\n  method: get\n  operationId: getRepairServiceInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/harktech-co-uk/agentic-access/harktech-co-uk-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- 3D Printing
- Electronics Repair
- Mail-in Service
- United Kingdom
- Custom Manufacturing
---
