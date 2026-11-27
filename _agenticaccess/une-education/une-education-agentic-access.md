---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: une-education-api-php-api-openapi.yml
  format: yaml
  label: une-education Api.php API
  slug: une-education-api-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/une-education/openapi/une-education-api-php-api-openapi.yml
- filename: une-education-calculate-duties-api-openapi.yml
  format: yaml
  label: une-education Calculate Duties API
  slug: une-education-calculate-duties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/une-education/openapi/une-education-calculate-duties-api-openapi.yml
- filename: une-education-restrictions-api-openapi.yml
  format: yaml
  label: une-education Restrictions API
  slug: une-education-restrictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/une-education/openapi/une-education-restrictions-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: une-education Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'une-education exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: une-education
provider_slug: une-education
slug: une-education-agentic-access
source_filename: une-education-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/une-education-api-php-api-openapi.yml, openapi/une-education-calculate-duties-api-openapi.yml,\n  openapi/une-education-restrictions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api.php?endpoint=ping\n  method: get\n  operationId: getApiPhp?endpoint=ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.php?endpoint=v1/search\n  method: get\n  operationId: getApiPhp?endpoint=v1Search\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.php?endpoint=v1/resolve\n  method: get\n  operationId: getApiPhp?endpoint=v1Resolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate-duties\n  method: post\n  operationId: calculateCustomsDuties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /restrictions\n  method: get\n  operationId: getRestrictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/une-education/agentic-access/une-education-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Compliance
- Trade
- Automation
---
