---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: liminal-history-api-openapi.yml
  format: yaml
  label: Liminal History API
  slug: liminal-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-history-api-openapi.yml
- filename: liminal-probe-config-api-openapi.yml
  format: yaml
  label: Liminal Probe Config API
  slug: liminal-probe-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-probe-config-api-openapi.yml
- filename: liminal-service-levels-api-openapi.yml
  format: yaml
  label: Liminal Service Levels API
  slug: liminal-service-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-service-levels-api-openapi.yml
- filename: liminal-services-api-openapi.yml
  format: yaml
  label: Liminal Services API
  slug: liminal-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-services-api-openapi.yml
- filename: liminal-thresholds-api-openapi.yml
  format: yaml
  label: Liminal Thresholds API
  slug: liminal-thresholds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-thresholds-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Liminal Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/thresholds/{serviceId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/thresholds/{serviceId}
operation_count: 7
overview: 'Liminal exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Liminal
provider_slug: liminal
slug: liminal-agentic-access
source_filename: liminal-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/liminal-status-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/service-levels\n  method: get\n  operationId: listServiceLevels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/probe-config\n\
  \  method: get\n  operationId: getProbeConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/history\n  method: get\n  operationId: listProbeHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/thresholds\n  method: get\n  operationId: listThresholdOverrides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/thresholds/{serviceId}\n  method: patch\n  operationId: upsertThresholdOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - mcp:write:mutative\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/thresholds/{serviceId}\n  method: delete\n  operationId: deleteThresholdOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - mcp:write:mutative\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/liminal/agentic-access/liminal-agentic-access.yml
summary_line: 7 operations · 2 acting · 2 human-in-the-loop
tags:
- Company
- Intelligence
- Data
- Analytics
- Fraud Prevention
---
