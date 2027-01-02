---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: exniche-com-check-api-openapi.yml
  format: yaml
  label: exNiche Check API
  slug: exniche-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-check-api-openapi.yml
- filename: exniche-com-gaps-api-openapi.yml
  format: yaml
  label: exNiche Gaps API
  slug: exniche-com-gaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-gaps-api-openapi.yml
- filename: exniche-com-keys-api-openapi.yml
  format: yaml
  label: exNiche Keys API
  slug: exniche-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-keys-api-openapi.yml
- filename: exniche-com-live-api-openapi.yml
  format: yaml
  label: exNiche Live API
  slug: exniche-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-live-api-openapi.yml
- filename: exniche-com-requests-api-openapi.yml
  format: yaml
  label: exNiche Requests API
  slug: exniche-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-requests-api-openapi.yml
- filename: exniche-com-retailers-api-openapi.yml
  format: yaml
  label: exNiche Retailers API
  slug: exniche-com-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-retailers-api-openapi.yml
- filename: exniche-com-search-api-openapi.yml
  format: yaml
  label: exNiche Search API
  slug: exniche-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-search-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: exNiche Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'exNiche exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: exNiche
provider_slug: exniche-com
slug: exniche-com-agentic-access
source_filename: exniche-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/exniche-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/gaps\n  method: get\n  operationId: listGaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: get\n  operationId: checkProductLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/retailers\n  method: get\n  operationId: findRetailers\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/live/search\n  method: get\n  operationId: liveSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/live/check\n  method: get\n  operationId: liveCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requests\n  method: get\n  operationId: listPublicProductRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n\
  \  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/exniche-com/agentic-access/exniche-com-agentic-access.yml
summary_line: 8 operations
tags:
- Company
- Shopping
- Product Search
- E-Commerce
- Price Tracking
- AI Agents
- MCP
- Retail
---
