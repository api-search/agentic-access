---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 14
api_specs:
- filename: brandfetch-io-agents-api-openapi.yml
  format: yaml
  label: Brandfetch Agents API
  slug: brandfetch-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-agents-api-openapi.yml
- filename: brandfetch-io-brands-api-openapi.yml
  format: yaml
  label: Brandfetch Brands API
  slug: brandfetch-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-brands-api-openapi.yml
- filename: brandfetch-io-context-api-openapi.yml
  format: yaml
  label: Brandfetch Context API
  slug: brandfetch-io-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-context-api-openapi.yml
- filename: brandfetch-io-search-api-openapi.yml
  format: yaml
  label: Brandfetch Search API
  slug: brandfetch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-search-api-openapi.yml
- filename: brandfetch-io-viewer-api-openapi.yml
  format: yaml
  label: Brandfetch Viewer API
  slug: brandfetch-io-viewer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-viewer-api-openapi.yml
consequence_counts:
  physical: 2
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Brandfetch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/agents/access
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/agents/access/sessions
operation_count: 16
overview: 'Brandfetch exposes 16 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Brandfetch
provider_slug: brandfetch-io
slug: brandfetch-io-agentic-access
source_filename: brandfetch-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/brandfetch-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 14\n    acting: 2\n  by_consequence:\n    read: 14\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/brands/{identifier}\n  method: get\n  operationId: getBrandData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/brands/{identifier}\n  method: head\n  operationId: prefetchBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/brands/domain/{domain}\n\
  \  method: get\n  operationId: getBrandDataByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/brands/domain/{domain}\n  method: head\n  operationId: prefetchBrandByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/brands/ticker/{ticker}\n  method: get\n  operationId: getBrandDataByTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/brands/isin/{isin}\n  method: get\n  operationId: getBrandDataByIsin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/brands/crypto/{symbol}\n  method: get\n  operationId: getBrandDataByCrypto\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/search/{name}\n  method: get\n  operationId: searchBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/context/{domain}\n  method: get\n  operationId: getBrandContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/brands/transaction\n  method: post\n  operationId: getBrandFromTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/brands/batch\n  method: post\n  operationId: getBrandBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/viewer\n  method: get\n  operationId: getViewer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/access\n  method: get\n  operationId: getAgentAccessOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/access\n  method: post\n  operationId: purchaseAgentAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/access/sessions\n  method: post\n  operationId: createAgentAccessSession\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/access/sessions/{id}\n  method: get\n  operationId: collectAgentAccessSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/brandfetch-io/agentic-access/brandfetch-io-agentic-access.yml
summary_line: 16 operations · 2 acting
tags:
- Company
- Brand Data
- Logo
- Company Data
- Data Enrichment
- Transaction Enrichment
- MCP
- Agents
---
