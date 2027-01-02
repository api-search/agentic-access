---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: boliviablue-com-blue-rate-api-openapi.yml
  format: yaml
  label: Bolivia Blue Blue Rate API
  slug: boliviablue-com-blue-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boliviablue-com/openapi/boliviablue-com-blue-rate-api-openapi.yml
- filename: boliviablue-com-health-api-openapi.yml
  format: yaml
  label: Bolivia Blue Health API
  slug: boliviablue-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boliviablue-com/openapi/boliviablue-com-health-api-openapi.yml
- filename: boliviablue-com-historical-data-csv-api-openapi.yml
  format: yaml
  label: Bolivia Blue Historical Data.csv API
  slug: boliviablue-com-historical-data-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boliviablue-com/openapi/boliviablue-com-historical-data-csv-api-openapi.yml
- filename: boliviablue-com-historical-data-json-api-openapi.yml
  format: yaml
  label: Bolivia Blue Historical Data.json API
  slug: boliviablue-com-historical-data-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boliviablue-com/openapi/boliviablue-com-historical-data-json-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bolivia Blue Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Bolivia Blue exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bolivia Blue
provider_slug: boliviablue-com
slug: boliviablue-com-agentic-access
source_filename: boliviablue-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/boliviablue-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/blue-rate\n  method: get\n  operationId: getBlueRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/historical-data.csv\n  method: get\n  operationId: downloadHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/historical-data.json\n  method: get\n  operationId:\
  \ getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/boliviablue-com/agentic-access/boliviablue-com-agentic-access.yml
summary_line: 4 operations
tags:
- Finance
- Exchange Rate
- Cryptocurrency
- Bolivia
- USDT
---
