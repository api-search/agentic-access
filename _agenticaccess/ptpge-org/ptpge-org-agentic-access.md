---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: ptpge-org-context-api-openapi.yml
  format: yaml
  label: PTPGE Context API
  slug: ptpge-org-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-context-api-openapi.yml
- filename: ptpge-org-ptpge-api-api-openapi.yml
  format: yaml
  label: PTPGE PTPGE API
  slug: ptpge-org-ptpge-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-ptpge-api-api-openapi.yml
- filename: ptpge-org-schemas-api-openapi.yml
  format: yaml
  label: PTPGE Schemas API
  slug: ptpge-org-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-schemas-api-openapi.yml
- filename: ptpge-org-scheme-api-openapi.yml
  format: yaml
  label: PTPGE Scheme API
  slug: ptpge-org-scheme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-scheme-api-openapi.yml
- filename: ptpge-org-search-index-api-openapi.yml
  format: yaml
  label: PTPGE Search Index API
  slug: ptpge-org-search-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-search-index-api-openapi.yml
- filename: ptpge-org-suppliers-api-openapi.yml
  format: yaml
  label: PTPGE Suppliers API
  slug: ptpge-org-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-suppliers-api-openapi.yml
- filename: ptpge-org-terms-api-openapi.yml
  format: yaml
  label: PTPGE Terms API
  slug: ptpge-org-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-terms-api-openapi.yml
- filename: ptpge-org-version-api-openapi.yml
  format: yaml
  label: PTPGE Version API
  slug: ptpge-org-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-version-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PTPGE Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'PTPGE exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PTPGE
provider_slug: ptpge-org
slug: ptpge-org-agentic-access
source_filename: ptpge-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/ptpge-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheme\n  method: get\n  operationId: getScheme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /context\n  method: get\n  operationId: getContext\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /version\n  method: get\n  operationId: getVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId: getFullBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search-index\n  method: get\n  operationId: getSearchIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schemas\n  method: get\n  operationId: getSchemas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schemas/{name}/{version}.schema.json\n  method:\
  \ get\n  operationId: getJsonSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppliers\n  method: get\n  operationId: getSuppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ptpge-org/agentic-access/ptpge-org-agentic-access.yml
summary_line: 9 operations
tags:
- Print
- Specification
- Open Data
- Non-Profit
- Multilingual
---
