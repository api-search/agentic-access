---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: meacheal-ai-analytics-api-openapi.yml
  format: yaml
  label: MEACHEAL 品牌研究中心 Analytics API
  slug: meacheal-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meacheal-ai/openapi/meacheal-ai-analytics-api-openapi.yml
- filename: meacheal-ai-clusters-api-openapi.yml
  format: yaml
  label: MEACHEAL 品牌研究中心 Clusters API
  slug: meacheal-ai-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meacheal-ai/openapi/meacheal-ai-clusters-api-openapi.yml
- filename: meacheal-ai-fabrics-api-openapi.yml
  format: yaml
  label: MEACHEAL 品牌研究中心 Fabrics API
  slug: meacheal-ai-fabrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meacheal-ai/openapi/meacheal-ai-fabrics-api-openapi.yml
- filename: meacheal-ai-suppliers-api-openapi.yml
  format: yaml
  label: MEACHEAL 品牌研究中心 Suppliers API
  slug: meacheal-ai-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meacheal-ai/openapi/meacheal-ai-suppliers-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MEACHEAL 品牌研究中心 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'MEACHEAL 品牌研究中心 exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MEACHEAL 品牌研究中心
provider_slug: meacheal-ai
slug: meacheal-ai-agentic-access
source_filename: meacheal-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/meacheal-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/suppliers\n  method: get\n  operationId: searchSuppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suppliers/{supplier_id}\n  method: get\n  operationId: getSupplierDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fabrics\n  method: get\n  operationId:\
  \ searchFabrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fabrics/{fabric_id}\n  method: get\n  operationId: getFabricDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters\n  method: get\n  operationId: searchClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/compare\n  method: get\n  operationId: compareClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/discrepancy\n  method: get\n  operationId: detectDiscrepancy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suppliers/{supplier_id}/fabrics\n  method: get\n  operationId: getSupplierFabrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fabrics/{fabric_id}/suppliers\n  method: get\n  operationId: getFabricSuppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/meacheal-ai/agentic-access/meacheal-ai-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Artificial Intelligence
- Fashion
- Research
- Data
---
