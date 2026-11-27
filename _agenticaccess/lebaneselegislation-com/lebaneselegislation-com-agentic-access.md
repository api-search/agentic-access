---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: lebaneselegislation-com-gazette-api-openapi.yml
  format: yaml
  label: Lebanese Legislation Gazette API
  slug: lebaneselegislation-com-gazette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lebaneselegislation-com/openapi/lebaneselegislation-com-gazette-api-openapi.yml
- filename: lebaneselegislation-com-law-api-openapi.yml
  format: yaml
  label: Lebanese Legislation Law API
  slug: lebaneselegislation-com-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lebaneselegislation-com/openapi/lebaneselegislation-com-law-api-openapi.yml
- filename: lebaneselegislation-com-laws-api-openapi.yml
  format: yaml
  label: Lebanese Legislation Laws API
  slug: lebaneselegislation-com-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lebaneselegislation-com/openapi/lebaneselegislation-com-laws-api-openapi.yml
- filename: lebaneselegislation-com-lebanese-legislation-api-api-openapi.yml
  format: yaml
  label: Lebanese Legislation Lebanese Legislation API
  slug: lebaneselegislation-com-lebanese-legislation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lebaneselegislation-com/openapi/lebaneselegislation-com-lebanese-legislation-api-api-openapi.yml
- filename: lebaneselegislation-com-openapi-json-api-openapi.yml
  format: yaml
  label: Lebanese Legislation Openapi.json API
  slug: lebaneselegislation-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lebaneselegislation-com/openapi/lebaneselegislation-com-openapi-json-api-openapi.yml
- filename: lebaneselegislation-com-ruling-api-openapi.yml
  format: yaml
  label: Lebanese Legislation Ruling API
  slug: lebaneselegislation-com-ruling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lebaneselegislation-com/openapi/lebaneselegislation-com-ruling-api-openapi.yml
- filename: lebaneselegislation-com-search-api-openapi.yml
  format: yaml
  label: Lebanese Legislation Search API
  slug: lebaneselegislation-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lebaneselegislation-com/openapi/lebaneselegislation-com-search-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lebanese Legislation Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Lebanese Legislation exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lebanese Legislation
provider_slug: lebaneselegislation-com
slug: lebaneselegislation-com-agentic-access
source_filename: lebaneselegislation-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lebaneselegislation-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/\n  method: get\n  operationId: apiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gazette/\n  method: get\n  operationId: listGazetteIssues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gazette/{id}/\n  method: get\n  operationId:\
  \ getGazetteIssue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/law/{id}/\n  method: get\n  operationId: getLaw\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/law/{id}/article/{n}/\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/law/{id}/calculated-current/\n  method: get\n  operationId: getCalculatedCurrent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/laws/\n  method: get\n  operationId: listLaws\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: openAPI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ruling/{id}/\n  method: get\n  operationId: getRuling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lebaneselegislation-com/agentic-access/lebaneselegislation-com-agentic-access.yml
summary_line: 10 operations
tags:
- Legal
- Legislation
- Lebanon
- Open Data
- Free
---
