---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: dropify-cloud-changes-api-openapi.yml
  format: yaml
  label: Dropify Changes API
  slug: dropify-cloud-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-changes-api-openapi.yml
- filename: dropify-cloud-dropify-api-api-openapi.yml
  format: yaml
  label: Dropify Dropify API
  slug: dropify-cloud-dropify-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-dropify-api-api-openapi.yml
- filename: dropify-cloud-mcp-api-openapi.yml
  format: yaml
  label: Dropify MCP API
  slug: dropify-cloud-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-mcp-api-openapi.yml
- filename: dropify-cloud-me-api-openapi.yml
  format: yaml
  label: Dropify Me API
  slug: dropify-cloud-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-me-api-openapi.yml
- filename: dropify-cloud-openapi-json-api-openapi.yml
  format: yaml
  label: Dropify Openapi.json API
  slug: dropify-cloud-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-openapi-json-api-openapi.yml
- filename: dropify-cloud-products-api-openapi.yml
  format: yaml
  label: Dropify Products API
  slug: dropify-cloud-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-products-api-openapi.yml
- filename: dropify-cloud-search-api-openapi.yml
  format: yaml
  label: Dropify Search API
  slug: dropify-cloud-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-search-api-openapi.yml
- filename: dropify-cloud-stores-api-openapi.yml
  format: yaml
  label: Dropify Stores API
  slug: dropify-cloud-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-stores-api-openapi.yml
- filename: dropify-cloud-artists-api-openapi.yml
  format: yaml
  label: Dropify Artists API
  slug: dropify-cloud-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-artists-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dropify Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp/{token}
operation_count: 11
overview: 'Dropify exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dropify
provider_slug: dropify-cloud
slug: dropify-cloud-agentic-access
source_filename: dropify-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/dropify-cloud-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId:\
  \ getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artists\n  method: get\n  operationId: listArtists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores\n  method: get\n  operationId: listStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n\
  \  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: postMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/{token}\n  method: post\n  operationId: postMcpWithToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dropify-cloud/agentic-access/dropify-cloud-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- Merchandise
- E-Commerce
- Inventory
- Restock Alerts
- Product Data
- MCP
- Discord
---
