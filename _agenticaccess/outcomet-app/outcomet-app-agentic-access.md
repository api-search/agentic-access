---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: outcomet-app-ask-api-openapi.yml
  format: yaml
  label: Outcomet Ask API
  slug: outcomet-app-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outcomet-app/openapi/outcomet-app-ask-api-openapi.yml
- filename: outcomet-app-batch-api-openapi.yml
  format: yaml
  label: Outcomet Batch API
  slug: outcomet-app-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outcomet-app/openapi/outcomet-app-batch-api-openapi.yml
- filename: outcomet-app-discovery-api-openapi.yml
  format: yaml
  label: Outcomet Discovery API
  slug: outcomet-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outcomet-app/openapi/outcomet-app-discovery-api-openapi.yml
- filename: outcomet-app-mcp-api-openapi.yml
  format: yaml
  label: Outcomet MCP API
  slug: outcomet-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outcomet-app/openapi/outcomet-app-mcp-api-openapi.yml
- filename: outcomet-app-onboarding-api-openapi.yml
  format: yaml
  label: Outcomet Onboarding API
  slug: outcomet-app-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outcomet-app/openapi/outcomet-app-onboarding-api-openapi.yml
- filename: outcomet-app-sandbox-api-openapi.yml
  format: yaml
  label: Outcomet Sandbox API
  slug: outcomet-app-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outcomet-app/openapi/outcomet-app-sandbox-api-openapi.yml
consequence_counts:
  read: 7
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Outcomet Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Outcomet exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Outcomet
provider_slug: outcomet-app
slug: outcomet-app-agentic-access
source_filename: outcomet-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/outcomet-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 7\n    acting: 4\n  by_consequence:\n    read: 7\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: getAgentIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n\
  \  operationId: getApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: askOutcometGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askOutcometPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/docs\n  method: post\n  operationId: invokeDocsMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox\n  method: get\n  operationId: getSandboxDescriptor\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/register\n  method: get\n  operationId: getAgentRegistrationDescriptor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/batch\n  method: post\n  operationId: batchReadRequests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: invokeProductMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - product_context:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/outcomet-app/agentic-access/outcomet-app-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Company
- Product Management
- Feedback
- Decision-Making
---
