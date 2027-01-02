---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: sorted-travel-api-keys-api-openapi.yml
  format: yaml
  label: Sorted Travel Api Keys API
  slug: sorted-travel-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-api-keys-api-openapi.yml
- filename: sorted-travel-batch-api-openapi.yml
  format: yaml
  label: Sorted Travel Batch API
  slug: sorted-travel-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-batch-api-openapi.yml
- filename: sorted-travel-destinations-api-openapi.yml
  format: yaml
  label: Sorted Travel Destinations API
  slug: sorted-travel-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-destinations-api-openapi.yml
- filename: sorted-travel-jobs-api-openapi.yml
  format: yaml
  label: Sorted Travel Jobs API
  slug: sorted-travel-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-jobs-api-openapi.yml
- filename: sorted-travel-mcp-api-openapi.yml
  format: yaml
  label: Sorted Travel MCP API
  slug: sorted-travel-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-mcp-api-openapi.yml
- filename: sorted-travel-sandbox-api-openapi.yml
  format: yaml
  label: Sorted Travel Sandbox API
  slug: sorted-travel-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-sandbox-api-openapi.yml
- filename: sorted-travel-status-api-openapi.yml
  format: yaml
  label: Sorted Travel Status API
  slug: sorted-travel-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-status-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sorted Travel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Sorted Travel exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sorted Travel
provider_slug: sorted-travel
slug: sorted-travel-agentic-access
source_filename: sorted-travel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/sorted-travel-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/status\n  method: get\n  operationId: getApiV1Status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox\n  method: get\n  operationId: getSandboxEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method:\
  \ get\n  operationId: getSandboxApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: post\n  operationId: createSandboxApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/destinations\n  method: get\n  operationId: listDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/batch\n  method: post\n  operationId: createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs\n  method: post\n  operationId: createAsyncJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{job_id}\n  method: get\n  operationId: getAsyncJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: mcpStreamableHttpGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpStreamableHttp\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - profile.read\n    - profile.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sorted-travel/agentic-access/sorted-travel-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Travel
- PersonalPlanner
- DestinationRanking
- Weather
- Visa
---
