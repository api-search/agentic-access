---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: prosyo-com-content-api-openapi.yml
  format: yaml
  label: Prosyo Content API
  slug: prosyo-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-content-api-openapi.yml
- filename: prosyo-com-health-api-openapi.yml
  format: yaml
  label: Prosyo Health API
  slug: prosyo-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-health-api-openapi.yml
- filename: prosyo-com-overview-api-openapi.yml
  format: yaml
  label: Prosyo Overview API
  slug: prosyo-com-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-overview-api-openapi.yml
- filename: prosyo-com-page-api-openapi.yml
  format: yaml
  label: Prosyo Page API
  slug: prosyo-com-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-page-api-openapi.yml
- filename: prosyo-com-search-api-openapi.yml
  format: yaml
  label: Prosyo Search API
  slug: prosyo-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosyo-com/openapi/prosyo-com-search-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prosyo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Prosyo exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prosyo
provider_slug: prosyo-com
slug: prosyo-com-agentic-access
source_filename: prosyo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/prosyo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /page\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content\n  method: get\n  operationId: listContent\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /overview\n  method: get\n  operationId: getOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prosyo-com/agentic-access/prosyo-com-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Artificial Intelligence
- Outreach
- Sales
- Marketing
---
