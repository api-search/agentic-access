---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: harpd-com-agent-api-openapi.yml
  format: yaml
  label: Harpd Agent API
  slug: harpd-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harpd-com/openapi/harpd-com-agent-api-openapi.yml
- filename: harpd-com-payments-api-openapi.yml
  format: yaml
  label: Harpd Payments API
  slug: harpd-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harpd-com/openapi/harpd-com-payments-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Harpd Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Harpd exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Harpd
provider_slug: harpd-com
slug: harpd-com-agentic-access
source_filename: harpd-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/harpd-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/v1/catalog\n  method: get\n  operationId: getAgentCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/rankings\n  method: get\n  operationId: getAgentRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/products/{slug}\n  method: get\n\
  \  operationId: getAgentProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/premium/demo\n  method: get\n  operationId: getPremiumDemo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/premium/rank-intelligence\n  method: get\n  operationId: getRankIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/test\n  method: get\n  operationId: getAgentTestResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/config\n  method: get\n  operationId: getPaymentConfig\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/health\n  method: get\n  operationId: getPaymentHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/harpd-com/agentic-access/harpd-com-agentic-access.yml
summary_line: 8 operations
tags:
- Artificial Intelligence
- Rankings
- Data
- Research
- Open Data
- Company
---
