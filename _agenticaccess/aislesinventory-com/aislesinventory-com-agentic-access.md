---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: aislesinventory-com-agent-api-openapi.yml
  format: yaml
  label: Aisles Inc. Agent API
  slug: aislesinventory-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aislesinventory-com/openapi/aislesinventory-com-agent-api-openapi.yml
- filename: aislesinventory-com-jobs-api-openapi.yml
  format: yaml
  label: Aisles Inc. Jobs API
  slug: aislesinventory-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aislesinventory-com/openapi/aislesinventory-com-jobs-api-openapi.yml
- filename: aislesinventory-com-sandbox-api-openapi.yml
  format: yaml
  label: Aisles Inc. Sandbox API
  slug: aislesinventory-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aislesinventory-com/openapi/aislesinventory-com-sandbox-api-openapi.yml
- filename: aislesinventory-com-search-api-openapi.yml
  format: yaml
  label: Aisles Inc. Search API
  slug: aislesinventory-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aislesinventory-com/openapi/aislesinventory-com-search-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Aisles Inc. Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Aisles Inc. exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aisles Inc.
provider_slug: aislesinventory-com
slug: aislesinventory-com-agentic-access
source_filename: aislesinventory-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/aislesinventory-com-openapi.json, openapi/aislesinventory-com-sandbox-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:inventory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/batch\n  method: post\n  operationId: searchBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: post\n  operationId: createSearchJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getSearchJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/search\n  method: get\n  operationId: searchInventoryAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:inventory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sandbox/search\n  method: get\n  operationId: searchSandbox\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:inventory\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aislesinventory-com/agentic-access/aislesinventory-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Inventory
- Retail
- Stocks
- US
---
