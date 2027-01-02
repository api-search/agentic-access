---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: whichapi-dev-business-days-api-openapi.yml
  format: yaml
  label: whichapi Business Days API
  slug: whichapi-dev-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichapi-dev/openapi/whichapi-dev-business-days-api-openapi.yml
- filename: whichapi-dev-email-api-openapi.yml
  format: yaml
  label: whichapi Email API
  slug: whichapi-dev-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichapi-dev/openapi/whichapi-dev-email-api-openapi.yml
- filename: whichapi-dev-fx-api-openapi.yml
  format: yaml
  label: whichapi Fx API
  slug: whichapi-dev-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichapi-dev/openapi/whichapi-dev-fx-api-openapi.yml
- filename: whichapi-dev-holidays-api-openapi.yml
  format: yaml
  label: whichapi Holidays API
  slug: whichapi-dev-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichapi-dev/openapi/whichapi-dev-holidays-api-openapi.yml
- filename: whichapi-dev-request-api-openapi.yml
  format: yaml
  label: whichapi Request API
  slug: whichapi-dev-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichapi-dev/openapi/whichapi-dev-request-api-openapi.yml
- filename: whichapi-dev-sanctions-api-openapi.yml
  format: yaml
  label: whichapi Sanctions API
  slug: whichapi-dev-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichapi-dev/openapi/whichapi-dev-sanctions-api-openapi.yml
- filename: whichapi-dev-search-api-openapi.yml
  format: yaml
  label: whichapi Search API
  slug: whichapi-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichapi-dev/openapi/whichapi-dev-search-api-openapi.yml
- filename: whichapi-dev-time-api-openapi.yml
  format: yaml
  label: whichapi Time API
  slug: whichapi-dev-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichapi-dev/openapi/whichapi-dev-time-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: whichapi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'whichapi exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: whichapi
provider_slug: whichapi-dev
slug: whichapi-dev-agentic-access
source_filename: whichapi-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/whichapi-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 1\n    connected: 8\n  by_consequence:\n    write: 1\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /request\n  method: post\n  operationId: requestService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: get\n  operationId: findServices\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business-days\n  method: get\n  operationId: tool_business_days\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/validate\n  method: get\n  operationId: tool_email\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fx\n  method: get\n  operationId: tool_fx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/holidays\n  method: get\n  operationId: tool_holidays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions/wallet\n  method: get\n  operationId: tool_sanctions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: findServicesPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/time\n  method: get\n  operationId: tool_time\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/whichapi-dev/agentic-access/whichapi-dev-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Search
- AI Agents
- Pay-per-call
- MCP
- API Discovery
- x402
- A2A
---
