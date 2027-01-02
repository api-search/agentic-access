---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: landytech-analytics-api-openapi.yml
  format: yaml
  label: Landytech Analytics API
  slug: landytech-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-analytics-api-openapi.yml
- filename: landytech-entity-api-openapi.yml
  format: yaml
  label: Landytech Entity API
  slug: landytech-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-entity-api-openapi.yml
- filename: landytech-position-api-openapi.yml
  format: yaml
  label: Landytech Position API
  slug: landytech-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-position-api-openapi.yml
- filename: landytech-transaction-api-openapi.yml
  format: yaml
  label: Landytech Transaction API
  slug: landytech-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-transaction-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Landytech Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Landytech exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Landytech
provider_slug: landytech
slug: landytech-agentic-access
source_filename: landytech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: generated\nsource: openapi/landytech-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/entities\n  method: get\n  operationId: getEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/transactions/{entityId}\n  method: get\n  operationId: getTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/positions/{entityId}\n  method: get\n\
  \  operationId: getPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/analytics\n  method: post\n  operationId: getAnalyticsData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/landytech/agentic-access/landytech-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Investment
- Wealth Management
- Asset Aggregation
- Financial Technology
---
