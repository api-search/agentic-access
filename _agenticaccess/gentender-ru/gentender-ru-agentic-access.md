---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: gentender-ru-agent-api-openapi.yml
  format: yaml
  label: GenTender Agent API
  slug: gentender-ru-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentender-ru/openapi/gentender-ru-agent-api-openapi.yml
- filename: gentender-ru-gisp-api-openapi.yml
  format: yaml
  label: GenTender Gisp API
  slug: gentender-ru-gisp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentender-ru/openapi/gentender-ru-gisp-api-openapi.yml
- filename: gentender-ru-predictor-api-openapi.yml
  format: yaml
  label: GenTender Predictor API
  slug: gentender-ru-predictor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentender-ru/openapi/gentender-ru-predictor-api-openapi.yml
- filename: gentender-ru-tenders-api-openapi.yml
  format: yaml
  label: GenTender Tenders API
  slug: gentender-ru-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentender-ru/openapi/gentender-ru-tenders-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GenTender Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'GenTender exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GenTender
provider_slug: gentender-ru
slug: gentender-ru-agentic-access
source_filename: gentender-ru-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gentender-ru-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tenders/search\n  method: get\n  operationId: searchTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/documents\n  method: get\n  operationId: getTenderDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tenders/{regNumber}/files\n  method: get\n\
  \  operationId: getPlatformFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gisp/manufacturers\n  method: get\n  operationId: findManufacturers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gisp/search\n  method: get\n  operationId: findOkpdCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tenders/stats\n  method: get\n  operationId: getCatalogStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/predictor/batch\n  method: get\n  operationId: predictCompetition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gentender-ru/agentic-access/gentender-ru-agentic-access.yml
summary_line: 7 operations
tags:
- Software-as-a-Service
- Procurement
- Artificial Intelligence
- Russian
- Government
---
