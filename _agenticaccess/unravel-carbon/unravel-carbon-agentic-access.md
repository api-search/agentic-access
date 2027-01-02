---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 10
api_specs:
- filename: unravel-carbon-admin-api-openapi.yml
  format: yaml
  label: Unravel Carbon Admin API
  slug: unravel-carbon-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unravel-carbon/openapi/unravel-carbon-admin-api-openapi.yml
- filename: unravel-carbon-analytics-reporting-api-openapi.yml
  format: yaml
  label: Unravel Carbon Analytics & Reporting API
  slug: unravel-carbon-analytics-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unravel-carbon/openapi/unravel-carbon-analytics-reporting-api-openapi.yml
- filename: unravel-carbon-data-ingestion-api-openapi.yml
  format: yaml
  label: Unravel Carbon Data Ingestion API
  slug: unravel-carbon-data-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unravel-carbon/openapi/unravel-carbon-data-ingestion-api-openapi.yml
- filename: unravel-carbon-reference-metadata-api-openapi.yml
  format: yaml
  label: Unravel Carbon Reference & Metadata API
  slug: unravel-carbon-reference-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unravel-carbon/openapi/unravel-carbon-reference-metadata-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Unravel Carbon Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ingest/purchase_goods_and_services
operation_count: 13
overview: 'Unravel Carbon exposes 13 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unravel Carbon
provider_slug: unravel-carbon
slug: unravel-carbon-agentic-access
source_filename: unravel-carbon-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/unravel-carbon-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 10\n    acting: 3\n  by_consequence:\n    read: 10\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /emissions/raw/\n  method: get\n  operationId: getRawEmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export/emission/aggregated\n  method: post\n  operationId: getAggregatedEmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /export/status/{task_id}\n  method: get\n  operationId: getExportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emissions/updates\n  method: get\n  operationId: checkEmissionsUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities\n  method: get\n  operationId: getFacilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emissions/categories\n  method: get\n  operationId: getEmissionCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/active-users\n  method: get\n  operationId: getActiveUsers\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/user-to-roles\n  method: get\n  operationId: getUserToRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/role-permissions\n  method: get\n  operationId: getRolePermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/access-events\n  method: get\n  operationId: getAccessEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingest/electricity\n  method: post\n  operationId: ingestElectricity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest/scope1_fuel\n  method: post\n  operationId: ingestScope1Fuel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest/purchase_goods_and_services\n  method: post\n  operationId: ingestPurchaseGoodsAndServices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/unravel-carbon/agentic-access/unravel-carbon-agentic-access.yml
summary_line: 13 operations · 3 acting
tags:
- Company
- Carbon Accounting
- Sustainability
- ESG
- Emissions
- Climate
- Analytics
- Artificial Intelligence
---
