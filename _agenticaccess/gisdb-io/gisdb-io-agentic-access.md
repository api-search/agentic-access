---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: gisdb-io-gisdb-api-openapi.yml
  format: yaml
  label: GISDB Gisdb API
  slug: gisdb-io-gisdb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-gisdb-api-openapi.yml
- filename: gisdb-io-mcp-api-openapi.yml
  format: yaml
  label: GISDB MCP API
  slug: gisdb-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-mcp-api-openapi.yml
- filename: gisdb-io-oauth-api-openapi.yml
  format: yaml
  label: GISDB OAuth API
  slug: gisdb-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-oauth-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GISDB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/gisdb/records/checkout
operation_count: 11
overview: 'GISDB exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GISDB
provider_slug: gisdb-io
slug: gisdb-io-agentic-access
source_filename: gisdb-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/gisdb-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    physical: 1\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/gisdb/leads\n  method: get\n  operationId: getGisdbPropertyObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gisdb/leads\n  method: post\n  operationId: queryGisdbPropertyObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/gisdb/leads/{state}/{county}\n  method: get\n  operationId: getGisdbCountyStackedLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gisdb/records/catalog\n  method: get\n  operationId: listRecordsPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gisdb/records/checkout\n  method: post\n  operationId: checkoutRecordsPackage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gisdb/records/download\n  method: get\n  operationId:\
  \ downloadRecordsPackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gisdb/records/receipt\n  method: get\n  operationId: getRecordsReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools\n  method: get\n  operationId: listMcpTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId:\
  \ oauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauthTokenExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gisdb-io/agentic-access/gisdb-io-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Company
- Property Records
- Real Estate
- GIS
- Leads
- County Data
- MCP
---
