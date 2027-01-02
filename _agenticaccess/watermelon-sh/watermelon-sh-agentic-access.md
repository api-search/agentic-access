---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: watermelon-sh-catalog-api-openapi.yml
  format: yaml
  label: Watermelon Catalog API
  slug: watermelon-sh-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-catalog-api-openapi.yml
- filename: watermelon-sh-docs-api-openapi.yml
  format: yaml
  label: Watermelon Docs API
  slug: watermelon-sh-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-docs-api-openapi.yml
- filename: watermelon-sh-products-api-openapi.yml
  format: yaml
  label: Watermelon Products API
  slug: watermelon-sh-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-products-api-openapi.yml
- filename: watermelon-sh-studio-api-openapi.yml
  format: yaml
  label: Watermelon Studio API
  slug: watermelon-sh-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-studio-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Watermelon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Watermelon exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Watermelon
provider_slug: watermelon-sh
slug: watermelon-sh-agentic-access
source_filename: watermelon-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/studio-openapi.json, openapi/ui-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/studio\n  method: get\n  operationId: getStudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{slug}\n  method: get\n\
  \  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/summary\n  method: get\n  operationId: getCatalogSummaryV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog/summary\n  method: get\n  operationId: getCatalogSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/entries\n  method: get\n  operationId: listCatalogEntriesV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog/entries\n  method: get\n  operationId: listCatalogEntries\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/entries/{kind}/{slug}\n  method: get\n  operationId: getCatalogEntryV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog/entries/{kind}/{slug}\n  method: get\n  operationId: getCatalogEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs\n  method: get\n  operationId: getApiDocsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/watermelon-sh/agentic-access/watermelon-sh-agentic-access.yml
summary_line: 10 operations
tags:
- Design
- Startups
- UI
- Component Library
- Artificial Intelligence
---
