---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: onyphe-asd-api-openapi.yml
  format: yaml
  label: ONYPHE ASD API
  slug: onyphe-asd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onyphe/openapi/onyphe-asd-api-openapi.yml
- filename: onyphe-discovery-api-openapi.yml
  format: yaml
  label: ONYPHE Discovery API
  slug: onyphe-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onyphe/openapi/onyphe-discovery-api-openapi.yml
- filename: onyphe-export-api-openapi.yml
  format: yaml
  label: ONYPHE Export API
  slug: onyphe-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onyphe/openapi/onyphe-export-api-openapi.yml
- filename: onyphe-search-api-openapi.yml
  format: yaml
  label: ONYPHE Search API
  slug: onyphe-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onyphe/openapi/onyphe-search-api-openapi.yml
consequence_counts:
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ONYPHE Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'ONYPHE exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ONYPHE
provider_slug: onyphe
slug: onyphe-agentic-access
source_filename: onyphe-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/onyphe-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 2\n    acting: 2\n  by_consequence:\n    read: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /search/\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export/\n  method: get\n  operationId: export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/discovery/{category}/asset\n  method: post\n  operationId:\
  \ bulkDiscovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asd/pivot/query\n  method: post\n  operationId: asdPivotQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/onyphe/agentic-access/onyphe-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Attack Surface Management
- Threat Intelligence
- Internet Scanning
- Passive DNS
- Vulnerability Data
---
